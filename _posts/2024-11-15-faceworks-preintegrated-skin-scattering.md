---
layout: post
title: "FaceWorks 中的预积分皮肤次表面散射"
date: 2024-11-15 23:07:00 +0800
no-catalog: false
tags:
  - Technical Artist
  - Graphics Sutdy
typora-root-url: ../
typora-copy-images-to: ../assets/images/faceworks-preintegrated-skin-scattering
---

前段时间工作的时候，捣鼓皮肤渲染时，想了个办法截帧了逆水寒的手游，在查看皮肤渲染效果的时候，发现了两张LUT。众所都周知的预积分皮肤渲染似乎用的是下面的那张LUT，而上面这张是头一次看见，经过布尔老师（没错，就是那个牛头鸽身的聚聚 [@CGBull](https://www.zhihu.com/people/36d67ee747ac8568cee522f957cd3a70) ）的指点后，得知是NV古早的一个开源方案，因为感觉效果还不错，就自己研究了一下，顺便做个笔记给大家分享一下。
{: #skin-luts data-catalog="两张皮肤 LUT"}

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-01.png" alt="皮肤着色用的 LUT，中央偏红，右下角过渡为青绿色" loading="lazy" width="693" height="692">
</figure>

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-02.png" alt="阴影重映射用的 LUT，从左侧的黑红色过渡到右侧的浅色" loading="lazy" width="695" height="695">
</figure>

首先讲讲，关于两张LUT的生成方式，其实FaceWorks中有详细的实现源码，但是工程环境太老有点跑不动了，索性在Unity里用CS自己写一个离线的LUT烘培工具。
{: #bake-lut data-catalog="预积分 LUT 烘焙"}

在理解第一张LUT之前，其实得先聊聊，第二张常见的LUT的实现方式。知乎上也有挺多相关的思路方法，这里其实直接根据预积分分享PPT的公式硬解积分即可。只不过要注意原版PPT的公式稍微有点错误。关于公式的正确理解可以参考一下这篇文章

[预积分公式参考文章](https://zhuanlan.zhihu.com/p/384541607)

以下是CS部分的重点代码

<pre><code class="language-hlsl">#pragma kernel CSDiffuse

#define PI 3.14159265

float3 NvidiaDiffusionProfile(float r)
{
    return float3(0.0, 0.0, 0.0)
        + Gaussian(0.0064, r) * float3(0.233, 0.455, 0.649)
        + Gaussian(0.0484, r) * float3(0.100, 0.336, 0.344)
        + Gaussian(0.187, r) * float3(0.118, 0.198, 0.0)
        + Gaussian(0.567, r) * float3(0.113, 0.007, 0.007)
        + Gaussian(1.99, r) * float3(0.358, 0.004, 0.0)
        + Gaussian(7.41, r) * float3(0.078, 0.0, 0.0);
}

float3 BakeSkinDiffuseLUT(float2 uv)
{
    //ring integrate
    float NoL = uv.x;
    float INV_R = uv.y;

    float theta = acos(NoL * 2.0 - 1.0);
    float R = 1.0 / INV_R;

    float3 scatteringFactor = float3(0.0, 0.0, 0.0);
    float3 normalizationFactor = float3(0.0, 0.0, 0.0);

    for (float x = -PI; x &lt; PI; x += PI * 0.0001)
    {
        float dis = 2.0 * R * sin(x / 2);
        scatteringFactor += saturate(cos(x + theta)) * NvidiaDiffusionProfile(dis);
        normalizationFactor += NvidiaDiffusionProfile(dis);
    }

    float3 result = scatteringFactor / normalizationFactor;

    result = pow(abs(result), 1 / 2.2);
    return result;
}

[numthreads(8,8,1)]
void CSDiffuse(uint3 id : SV_DispatchThreadID)
{
    _LUT[id.xy] = float4(BakeSkinDiffuseLUT(id.xy / _LutSize).rgb, 1.0);
}</code></pre>

在<strong>BakeSkinDiffuseLUT</strong>方法的最后我加了一个Pow2.2的操作是因为，不加的话，生成的线性图LUT左上会有明显的<strong>断裂色带，</strong>如下图所示
{: #srgb data-catalog="色带与 sRGB"}

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-03.png" alt="Unity 中的线性 SkinDiffuseLut，左侧红色区域可见多条色带" loading="lazy" width="518" height="411">
</figure>

因此考虑使用SRGB格式的LUT来规避掉这点。

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-04.png" alt="Unity 中的 sRGB SkinDiffuseLut，红色区域渐变更平滑" loading="lazy" width="513" height="486">
</figure>

然后烘培完成后，我们就会得到如上的LUT图，该图就是标准的预积分SkinLUT。如果只是想实现标准的预积分皮肤，其实LUT到这一步就可以结束了。但是该图和FaceWorks中的那种红色的LUT图又有点区别，在UV的U轴开始坐标的颜色都是黑的，而我们这张图是红的。具体的原因先按下不表，可以等后续Shading的部分我们再统一陈述。

要与faceworks的效果一致，我们需要在积分后，做一个if的判断，当uv的x轴小于某一值时，我们LUT图的颜色取x坐标的数值即可。
{: #shadow-lut data-catalog="阴影 LUT 的边界处理"}

<pre><code class="language-hlsl">    float scale;
    if ((1.0-uv.x) * 5 &lt; 1024)
    {
        scale = saturate(min(float(uv.x) / 1, 1.0f) * 5);
    }</code></pre>

紧接着我们就得到了和faceWorks一样的图。

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-05.png" alt="调整 U 轴起始区域后，LUT 的左边缘变为黑色" loading="lazy" width="688" height="683">
</figure>

那么如何得到第一张图呢，在查看FaceWorks的源码后发现，实际上FaceWorks的LUT将UV的V轴进行了翻转，然后在积分完成后对其进行了一个Remap的操作。具体的代码如下
{: #diffuse-lut data-catalog="翻转与重映射"}

<pre><code class="language-hlsl">float3 BakeSkinDiffuseLUT(float2 uv)
{
    //ring integrate
    float NoL = uv.x;
    float INV_R = 1.0-uv.y;

    float theta = acos(NoL * 2.0 - 1.0);
    float R = 1.0 / INV_R;

    float3 scatteringFactor = float3(0.0, 0.0, 0.0);
    float3 normalizationFactor = float3(0.0, 0.0, 0.0);

    for (float x = -PI ; x &lt; PI; x += PI * 0.0001)
    {
        float dis = 2.0 * R * sin(x / 2);
        scatteringFactor += saturate(cos(x + theta)) * NvidiaDiffusionProfile(dis);
        normalizationFactor += NvidiaDiffusionProfile(dis);
    }

    float3 result = scatteringFactor / normalizationFactor;
    float rgbAdjust = -max(0.0f, NoL * 2.0 - 1.0) * 2.0f + 0.5f;
    result = result * 2.0f + rgbAdjust;
    //result = pow(abs(result), 1 / 2.2);
    return result;
}</code></pre>

相比之前的LUT烘培代码，可以看到其只是进行了一步<strong>rgbAdjust</strong>的操作，使用此代码进行烘焙后，我们即可得到本文的第一张图的LUT。

LUT烘焙的工作完成后，我们就可以进入到Shading计算的部分。这时候懂事的人肯定要问了，为啥平常的“预积分只要一张LUT，你这要两张？”（谁问你了）。 在这里，实际上两张图各有自己的用处。第一张绿色的LUT，我们会用在皮肤的Shading中，而第二张LUT，是用来对Shadow进行Remap的。
{: #penumbra data-catalog="阴影与半影泛红"}

在用原版LUT进行预积分渲染时，我们时常会将<strong>halflambert*shadow</strong>来统一作为LUT的U轴进行采样，但是这样做往往是有一定问题的，整个shadow的颜色实际0占大部分，在采样正常LUT时，如果curvature很高，那么整体的shadow和皮肤的背光面都会翻红，效果如下图所示。

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-06.png" alt="曲率过高时，面部和肩部的阴影大面积泛红" loading="lazy" width="741" height="669">
  <figcaption>Curvature过高暗部会整体全红</figcaption>
</figure>

但是往往我们需要皮肤泛红的部分，可能除了光照的明暗交界线外，只有在半影penumbra的部分，如下图的屏幕空间次表面散射类似。

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-07.png" alt="屏幕空间次表面散射效果，红色箭头指向鼻侧和肩部的明暗交界线" loading="lazy" width="795" height="700">
  <figcaption>屏幕空间次表面散射</figcaption>
</figure>

那么此时，faceworks的那第二张红色的LUT就会有用了，该LUT实际在U轴一开始的颜色是黑色，这样在进行shadow采样remap的时候，shadow会变红的部分只有半影的部分。

关于faceworks的第一张图的用法，则是在使用halflambert和curvature组成uv后，对贴图进行采样，并乘0.5再减0.25。代码部分如下图所示，其中还包括了BlurNomral的部分。
{: #skin-shading data-catalog="皮肤着色与法线混合"}

<pre><code class="language-hlsl">        //SSS
        half NBoL = dot(customLitData.NB, L);
        float2 UV = float2(dot(customLitData.NB, L) * 0.5 + 0.5, 1.0 - customSurfaceData.curvature);
        float3 SSS = SAMPLE_TEXTURE2D(_SkinDiffuseLut, sampler_SkinDiffuseLut, UV) * 0.5 - 0.25;
        float3 smoothFactor = saturate(1.0 - NBoL);
        smoothFactor *= smoothFactor;
        float3 normalG = normalize(lerp(customLitData.N, customLitData.NB, 0.3 + 0.7 * smoothFactor));
        float3 normalB = normalize(lerp(customLitData.N, customLitData.NB, smoothFactor));
        float NoLG = saturate(dot(normalG, L));
        float NoLB = saturate(dot(normalB, L));
        float3 SSSNoL = float3(saturate(NBoL), NoLG, NoLB);
        SSS += SSSNoL;
        //明度矫正
        SSS = saturate(SSS) * 1.25;

        //SSS Shadow
        float2 shadowUV = float2(shadow, 1);
        float3 SSSShadow = SAMPLE_TEXTURE2D(_SkinShadowLut, sampler_SkinShadowLut, shadowUV);</code></pre>

在shading完成后，我们会得到类似这样的结果。第一张的结果是FaceWorks的，第二张则是传统的预积分效果。可以看到第一张的效果在明暗交界线和半影部分的泛红还是会更明显一些，但是用了两张LUT。实际项目中要采用那种方案就见仁见智了。
{: #comparison data-catalog="渲染效果对比"}

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-08.png" alt="FaceWorks 渲染的面部与颈部阴影边缘" loading="lazy" width="860" height="806">
  <figcaption>FaceWorks</figcaption>
</figure>

<figure>
  <img src="/assets/images/faceworks-preintegrated-skin-scattering/figure-09.png" alt="传统预积分渲染的面部与颈部阴影边缘" loading="lazy" width="869" height="819">
  <figcaption>传统预积分</figcaption>
</figure>
