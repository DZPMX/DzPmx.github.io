---
layout: localwind3d
title: LocalWind3D
description: 基于体素的局部风场模拟和 NS 落叶交互
permalink: /works/localwind3d/
---

<div class="field-diagrams" role="group" aria-label="风场模拟">
  <figure>
    <h3>Cell 与覆盖利用率 <span>32 × 32 × 16 m</span></h3>
    <img src="{{ '/assets/works/localwind3d/cell-and-camera.gif' | relative_url }}" width="900" height="540" loading="lazy"
         alt="先比较 Cell。PC 网格为 64 × 64 × 32，格长 0.5 米。Mobile 为 32 × 32 × 16，格长 1 米。同一立方米分别有 8 格和 1 格。俯视图放大相机与角色，间距从 7 米缩短到 2.5 米。固定近景机位，将风场中心从角色位置移至相机前方 12 米，镜头后方的风场长度从 13.5 米减到 4 米。">
    <figcaption>近景时，风场前移，镜头后方的范围从 13.5 米缩至 4 米。按 84° 水平视角估算，视野内面积占比从 30.0% 升至 59.7%。</figcaption>
  </figure>
  <figure>
    <h3>风场模拟过程 <span>XY 切片</span></h3>
    <img src="{{ '/assets/works/localwind3d/slice-to-volume.gif' | relative_url }}" width="900" height="540" loading="lazy"
         alt="二维箭头展示扩散、定向 Motor 注入、正向平流和反向补偿。随后从局部网格拉远，显出完整的 XY 切片。青色轮廓标出这层切片在 64 × 64 × 32 的三维风场纹理中的位置。">
    <figcaption>用一张 XY 切片观察风速变化。导出时，青色轮廓标出这张切片在 3D Volume Texture 中的位置。</figcaption>
  </figure>
  <figure>
    <h3>小半径 Motor 跨格采样 <span>R = 0.35 m</span></h3>
    <img src="{{ '/assets/works/localwind3d/field-sampling.gif' | relative_url }}" width="900" height="540" loading="lazy"
         alt="定向 Motor 在两个边长 1 米的体素间移动。到达交界时，两个格心均漏采，在每格的交叠区域内按 3 × 3 × 3 采样，合计注入权重约为 19.53%。下方曲线同步对比两种权重。">
    <figcaption>交界处每格取 27 个点，按覆盖率加权。</figcaption>
  </figure>
</div>

<section class="motor-section" id="motor" aria-labelledby="motor-heading">
  <h2 id="motor-heading">Motor 组件</h2>
  <p>9 种风源中，7 种向模拟网格注入风速。球面吸附和柱面吸附只在导出 3D 纹理时叠加速度，不参与下一步模拟。图中参数为示例值。</p>

  <h3 class="motor-category" id="motor-shape">作用形状 <span lang="en">Shape</span></h3>
  <div class="field-diagrams" role="group" aria-labelledby="motor-shape">
    <figure>
      <h4>基础作用形状</h4>
      <img src="{{ '/assets/works/localwind3d/motor-shapes.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="球体半径从 80 增至 160 cm。切换到圆柱后先拉长轴线，再固定起始半径 100 cm，将末端半径调到 165 cm 和 60 cm，形成扩口和收口锥台。">
      <figcaption>球形范围由半径控制。圆柱的末端半径等于起始半径加上增量。正增量形成扩口，负增量形成收口。</figcaption>
    </figure>
    <figure>
      <h4>动态扫掠形状</h4>
      <img src="{{ '/assets/works/localwind3d/motor-sweep.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="移动风源作用于前后两帧中心连线附近。移动胶囊连接两帧剑身上的对应点，形成扫掠面。剑尖移动 180 cm，距剑根三分之一处移动 60 cm。">
      <figcaption>固定剑根挥动，移动胶囊覆盖整段剑身扫过的区域。两条金色轨迹的长度比为 3∶1，中点处的风速增量比也为 3∶1。</figcaption>
    </figure>
  </div>

  <h3 class="motor-category" id="motor-behavior">风场行为 <span lang="en">Behavior</span></h3>
  <div class="field-diagrams" role="group" aria-labelledby="motor-behavior">
    <figure>
      <h4>风向与投影</h4>
      <img src="{{ '/assets/works/localwind3d/motor-flow.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="固定球心右上方的观察点，依次展示定向、全向、旋涡。切到扩口锥台，先展示平行轴向风，再连接两个端面半径 75% 处的对应点，展示投影后的风向。">
      <figcaption>在球形范围内，金色箭头标出同一点的三种风向。切换到扩口锥台后，连接两端半径 75% 处的对应点，就能看出投影后的风向。</figcaption>
    </figure>
    <figure>
      <h4>吸附与形态控制</h4>
      <img src="{{ '/assets/works/localwind3d/motor-shells.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="示踪点先贴向球面，边旋转边向赤道聚拢成环。随后切换到柱面吸附，保持 260 cm/s 的绕轴速度，再加入 60 cm/s 的轴向速度，金线标出螺旋轨迹。">
      <figcaption>球面吸附配合赤道吸引，让示踪点聚成环。柱面吸附配合绕轴旋转和向上的轴向速度，让示踪点沿螺旋线升高。</figcaption>
    </figure>
  </div>
</section>
