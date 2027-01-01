---
layout: localwind3d
title: LocalWind3D
description: 基于体素的局部风场模拟和 NS 落叶交互
permalink: /works/localwind3d/
---

<nav class="wind-index" aria-label="项目详情目录">
  <a href="#architecture"><span>01</span>系统架构</a>
  <a href="#simulation"><span>02</span>风场模拟</a>
  <a href="#motor"><span>03</span>Motor 组件</a>
  <a href="#resources"><span>04</span>资源与同步</a>
  <a href="#niagara"><span>05</span>NS 交互</a>
</nav>

<section class="wind-chapter" id="architecture" aria-labelledby="architecture-heading">
  <h3 id="architecture-heading">系统架构 <span lang="en">Architecture</span></h3>
  <div class="field-diagrams">
    <figure class="wind-overview">
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="系统架构，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="register" data-ms="4000" aria-pressed="true">风源注册</button>
          <button type="button" data-clip="capture" data-ms="3850" aria-pressed="false">帧末采集</button>
          <button type="button" data-clip="snapshot" data-ms="4500" aria-pressed="false">输入快照</button>
          <button type="button" data-clip="views" data-ms="4000" aria-pressed="false">场景扩展</button>
          <button type="button" data-clip="render" data-ms="4250" aria-pressed="false">渲染调度</button>
          <button type="button" data-clip="consumers" data-ms="5000" aria-pressed="false">共享输出</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/architecture/cover.webp' | relative_url }}"
             data-mobile-cover="{{ '/assets/works/localwind3d/stages/architecture/mobile/cover.webp' | relative_url }}"
             width="1800" height="624" loading="lazy"
             alt="游戏线程的 Motor 组件注册到世界子系统。帧末，子系统采集风源参数、运动历史、网格配置、锚点和时间步长。模拟开启且锚点有效时，场景扩展为渲染器取得只读快照。渲染线程在 PreInitViews 中按需向 RDG 提交风场模拟。材质通过场景参数读取当前风场，Niagara 通过数据接口读取同一张三维纹理。">
      </div>
      <figcaption>主视图和场景捕捉共享同一份场景状态。每个场景每帧最多模拟一次，材质形变和 Niagara 落叶共用同一张风场纹理。</figcaption>
    </figure>
  </div>
</section>

<section class="wind-chapter" id="simulation" aria-labelledby="simulation-heading">
  <h3 id="simulation-heading">风场模拟 <span lang="en">Simulation</span></h3>
  <div class="field-diagrams">
    <figure>
      <h4>网格与视野覆盖 <span>32 × 32 × 16 m</span></h4>
      <img src="{{ '/assets/works/localwind3d/cell-and-camera.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="PC 网格为 64 × 64 × 32，格长 0.5 米。Mobile 为 32 × 32 × 16，格长 1 米。相机与角色的间距从 7 米缩短到 2.5 米。近景时将风场中心从角色位置移至相机前方 12 米，镜头后方的风场长度从 13.5 米减到 4 米。">
      <figcaption>近景时将风场中心移到相机前方。按图中 84° 水平视角估算，落在视野内的风场俯视面积占比从 30.0% 升至 59.7%。</figcaption>
    </figure>
    <figure>
      <h4>小半径风源跨格采样 <span>R = 0.35 m</span></h4>
      <img src="{{ '/assets/works/localwind3d/field-sampling.gif' | relative_url }}" width="900" height="540" loading="lazy"
           alt="定向 Motor 在两个边长 1 米的体素间移动。到达交界时，两个格心均漏采，在每格的交叠区域内按 3 × 3 × 3 采样，合计注入权重约为 19.53%。下方曲线同步对比两种权重。">
      <figcaption>风源移动到格子交界时，两个格心都可能漏采。图中在每格与风源的交叠区域取 27 个点，按覆盖率加权，减轻风速突变。</figcaption>
    </figure>
    <figure>
      <h4>从扩散到三维纹理 <span>XY 切片</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="从扩散到三维纹理，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="diffusion" data-ms="3100" aria-pressed="true" style="--stage-color: #7ebfff">Diffusion</button>
          <button type="button" data-clip="motor" data-ms="2750" aria-pressed="false" style="--stage-color: #ffbe62">Motor</button>
          <button type="button" data-clip="advection" data-ms="5000" aria-pressed="false">Advection</button>
          <button type="button" data-clip="export" data-ms="6150" aria-pressed="false" style="--stage-color: #bf9eff">Export</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/slice-to-volume/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="二维箭头展示扩散、定向 Motor 注入、正向平流和反向补偿。随后从局部网格拉远，显出完整的 XY 切片。青色轮廓标出这层切片在 64 × 64 × 32 的三维风场纹理中的位置。">
      </div>
      <figcaption>沿一张 XY 切片观察速度扩散、风源注入、正向平流和反向补偿。导出时，青色轮廓标出这层切片在三维纹理中的位置。</figcaption>
    </figure>
    <figure>
      <h4>GPU 调度优化 <span>25 → 8 Dispatches</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="GPU 调度优化，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="axes" data-ms="5000" aria-pressed="true">分轴调度</button>
          <button type="button" data-clip="xyz" data-ms="4500" aria-pressed="false">合并分量</button>
          <button type="button" data-clip="motors-forward" data-ms="5500" aria-pressed="false">最终方案</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/gpu-dispatch/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="以《战神 诸神黄昏》PC 版的 25 次调度为参照。LocalWind3D 合并 XYZ 分量并调整清零和复制后为 9 次。五轮扩散各调度一次，风源注入与正向平流合并后，总计 8 次。">
      </div>
      <figcaption>以《战神 诸神黄昏》PC 版为参照，按五轮扩散、无移格统计单步调度。合并 XYZ 分量并调整清零和复制后，调度从 25 次减至 9 次。风源注入与正向平流合并后，再减至 8 次。</figcaption>
    </figure>
  </div>
</section>

<section class="wind-chapter" id="motor" aria-labelledby="motor-heading">
  <h3 id="motor-heading">Motor 组件 <span lang="en">Motors</span></h3>
  <p>9 种风源中，7 种向模拟网格注入风速。球面吸附和柱面吸附只在导出 3D 纹理时叠加速度，不参与下一步模拟。图中参数为示例值。</p>

  <h4 class="motor-category" id="motor-shape">作用形状 <span lang="en">Shape</span></h4>
  <div class="field-diagrams" role="group" aria-labelledby="motor-shape">
    <figure>
      <h5>基础作用形状</h5>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="基础作用形状，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="sphere" data-ms="3500" aria-pressed="true" style="--stage-color: #7ebfff">球形</button>
          <button type="button" data-clip="cylinder" data-ms="3650" aria-pressed="false">等径圆柱</button>
          <button type="button" data-clip="taper" data-ms="5850" aria-pressed="false" style="--stage-color: #ffbe62">变径锥台</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/motor-shapes/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="球体半径从 80 增至 160 cm。切换到圆柱后先拉长轴线，再固定起始半径 100 cm，将末端半径调到 165 cm 和 60 cm，形成扩口和收口锥台。">
      </div>
      <figcaption>球形范围由半径控制。圆柱的末端半径等于起始半径加上增量。正增量形成扩口，负增量形成收口。</figcaption>
    </figure>
    <figure>
      <h5>动态扫掠形状</h5>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="动态扫掠形状，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="moving" data-ms="3900" aria-pressed="true" style="--stage-color: #7ebfff">Moving</button>
          <button type="button" data-clip="capsule" data-ms="4000" aria-pressed="false">Moving Capsule</button>
          <button type="button" data-clip="displacement" data-ms="4100" aria-pressed="false" style="--stage-color: #ffbe62">位移与增量</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/motor-sweep/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="移动风源作用于前后两帧中心连线附近。移动胶囊连接两帧剑身上的对应点，形成扫掠面。剑尖移动 180 cm，距剑根三分之一处移动 60 cm。">
      </div>
      <figcaption>固定剑根挥动，移动胶囊覆盖整段剑身扫过的区域。两条金色轨迹的长度比为 3∶1，中点处的风速增量比也为 3∶1。</figcaption>
    </figure>
  </div>

  <h4 class="motor-category" id="motor-behavior">风场行为 <span lang="en">Behavior</span></h4>
  <div class="field-diagrams" role="group" aria-labelledby="motor-behavior">
    <figure>
      <h5>风向与投影</h5>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="风向与投影，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="directional" data-ms="2600" aria-pressed="true" style="--stage-color: #7ebfff">定向</button>
          <button type="button" data-clip="omni" data-ms="2600" aria-pressed="false">全向</button>
          <button type="button" data-clip="vortex" data-ms="2600" aria-pressed="false" style="--stage-color: #bf9eff">旋涡</button>
          <button type="button" data-clip="projection" data-ms="7200" aria-pressed="false" style="--stage-color: #ffbe62">端面投影</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/motor-flow/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="固定球心右上方的观察点，依次展示定向、全向、旋涡。切到扩口锥台，先展示平行轴向风，再连接两个端面半径 75% 处的对应点，展示投影后的风向。">
      </div>
      <figcaption>在球形范围内，金色箭头标出同一点的三种风向。切换到扩口锥台后，连接两端半径 75% 处的对应点，就能看出投影后的风向。</figcaption>
    </figure>
    <figure>
      <h5>吸附与形态控制</h5>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="吸附与形态控制，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="sphere" data-ms="3300" aria-pressed="true" style="--stage-color: #7ebfff">球面吸附</button>
          <button type="button" data-clip="equator" data-ms="4300" aria-pressed="false" style="--stage-color: #bf9eff">聚向赤道</button>
          <button type="button" data-clip="cylinder" data-ms="3650" aria-pressed="false">柱面吸附</button>
          <button type="button" data-clip="spiral" data-ms="6250" aria-pressed="false" style="--stage-color: #ffbe62">螺旋上升</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/motor-shells/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="示踪点先贴向球面，边旋转边向赤道聚拢成环。随后切换到柱面吸附，保持 260 cm/s 的绕轴速度，再加入 60 cm/s 的轴向速度，金线标出螺旋轨迹。">
      </div>
      <figcaption>球面吸附配合赤道吸引，让示踪点聚成环。柱面吸附配合绕轴旋转和向上的轴向速度，让示踪点沿螺旋线升高。</figcaption>
    </figure>
  </div>
</section>

<section class="wind-chapter" id="resources" aria-labelledby="resources-heading">
  <h3 id="resources-heading">资源与同步 <span lang="en">GPU Resources</span></h3>
  <div class="field-diagrams">
    <figure>
      <h4>按需申请与跨帧复用 <span lang="en">RDG</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="按需申请与跨帧复用，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="create" data-ms="4250" aria-pressed="true">按需申请</button>
          <button type="button" data-clip="extract" data-ms="4000" aria-pressed="false">保留引用</button>
          <button type="button" data-clip="register" data-ms="4250" aria-pressed="false">跨帧注册</button>
          <button type="button" data-clip="reuse" data-ms="4500" aria-pressed="false">交替写入</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/gpu-resources/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="首次模拟申请并清零三个整数缓冲区，写入第一张三维纹理。场景保留资源引用，下一帧重新注册这些资源，再申请第二张输出纹理。后续更新时两张纹理轮流保存当前与历史风场。">
      </div>
      <figcaption>三块整数缓冲区和两张 RGBA16F 纹理跨帧复用。按前文网格规格估算，这五份资源的有效数据量为 PC 6.5 MiB、Mobile 832 KiB。</figcaption>
    </figure>
    <figure>
      <h4>读写依赖与同步 <span lang="en">Barrier</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="读写依赖与同步，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="group" data-ms="5500" aria-pressed="true">组内同步</button>
          <button type="button" data-clip="swap" data-ms="7600" aria-pressed="false">轮间交换</button>
          <button type="button" data-clip="scatter" data-ms="7800" aria-pressed="false">散射累加</button>
          <button type="button" data-clip="export" data-ms="5800" aria-pressed="false">导出清零</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/gpu-barriers/flow/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="同组线程写完共享内存再读邻格。以第一轮读 A 为例，五轮扩散后结果在 B。正向平流读完本格就清零，并把风速累加到 Scatter。反向补偿等这两项完成，读 Scatter 并将结果累加回 B。最后导出 B 并清零 Scatter。">
      </div>
      <figcaption>以第一轮读 A 为例，色条表示读写进度。反向补偿要等 B 清零完成（UAV 屏障），也要等 Scatter 从写入切到读取（UAV → SRV）。</figcaption>
    </figure>
  </div>
</section>

<section class="wind-chapter" id="niagara" aria-labelledby="niagara-heading">
  <h3 id="niagara-heading">NS 落叶交互 <span lang="en">Niagara</span></h3>
  <div class="field-diagrams">
    <figure>
      <h4>从粒子位置采样风速 <span lang="en">Local Wind DI</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="采样局部风场，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="position" data-ms="5100" aria-pressed="true" style="--stage-color: #7ebfff">位置映射</button>
          <button type="button" data-clip="sample" data-ms="5700" aria-pressed="false">风速采样</button>
          <button type="button" data-clip="bounds" data-ms="5500" aria-pressed="false" style="--stage-color: #ffbe62">越界处理</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/niagara-sampling/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="以中心位于世界原点的 PC 风场为例，叶片从 X 轴负 400 cm 移至正 400 cm，纹理坐标 U 从 0.375 变为 0.625。此处八个格心的风都朝右，左右两侧分别为 10 和 20 cm/s，等权插值得到 15 cm/s。U 等于 1 时仍可采样，大于 1 时返回零。">
      </div>
      <figcaption>GPU 粒子在 Particle Update 中通过 User.LocalWind 调用 SampleLocalWind，用叶片的世界位置查询风速。图中风场以世界原点为中心。越界或风场无效时返回零。</figcaption>
    </figure>
    <figure>
      <h4>水平风如何卷起落叶 <span lang="en">Ground Kick</span></h4>
      <div class="wind-player">
        <div class="wind-stages" role="group" aria-label="落叶受风响应，选择阶段播放，再次选择可重播" hidden>
          <button type="button" data-clip="contact" data-ms="5800" aria-pressed="true">贴地判定</button>
          <button type="button" data-clip="kick-45" data-ms="6100" aria-pressed="false" style="--stage-color: #ffbe62">斜向起叶</button>
          <button type="button" data-clip="air-45" data-ms="5500" aria-pressed="false">空中响应</button>
        </div>
        <img src="{{ '/assets/works/localwind3d/stages/niagara-leaves/cover.webp' | relative_url }}" width="900" height="466" loading="lazy"
             alt="叶片高出碰撞平面不超过 2 cm，受风前没有上升，且水平风速超过 5 cm/s 时，沿水平风向上抬 45 度，额外叠加速度。大小为超出阈值部分的 45 倍，最高 800 cm/s。示例风速为 15 cm/s，起叶速度增量为 450 cm/s。升空后只保留基础风速响应。">
      </div>
      <figcaption>贴地且受风前没有上升的叶片，在水平风速超过 5 cm/s 时会额外获得一个斜向上的冲量。金色箭头标出这次速度增量。升空后仍有基础风力响应，飞行轨迹为示意。</figcaption>
    </figure>
  </div>
</section>
