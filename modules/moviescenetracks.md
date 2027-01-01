---
layout: default
title: MovieSceneTracks
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge" style="background:linear-gradient(135deg,#8A5CF6 0%,#B08BF9 100%);">
      <span>M</span>
    </div>
    <div class="hero-info">
      <div class="hero-subtitle">Module / C++ Build Rule</div>
      <div class="hero-title mono">MovieSceneTracks</div>
      <div class="hero-tags">
        <span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Module</span>
        <span class="chip">extends <span class="mono">ModuleRules</span></span>
        <span class="chip">13 dependencies</span>
      </div>
    </div>
  </div>
  <div class="meta-grid">
    <div class="meta-item"><div class="meta-label">Type</div><div class="meta-value mono">Module</div></div>
    <div class="meta-item"><div class="meta-label">Base</div><div class="meta-value mono">ModuleRules</div></div>
    <div class="meta-item"><div class="meta-label">Dependencies</div><div class="meta-value mono">13</div></div>
    <div class="meta-item"><div class="meta-label">Language</div><div class="meta-value">C# (Build.cs)</div></div>
    <div class="meta-item file-col"><div class="meta-label">File</div><div class="file-path mono">Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs</div></div>
  </div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Overview<span class="card-title-cn">概览</span></div>
      <div class="desc-body">
<div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">该模块依赖于其他 13 个模块：AnimGraphRuntime、AnimationCore、AssetRegistry、AudioMixer、Constraints、Core、CoreUObject、EditorFramework、Engine、MovieScene、PropertyPath、SlateCore、TimeManagement。</div><div class="lang-content">This module depends on 13 other module(s): AnimGraphRuntime, AnimationCore, AssetRegistry, AudioMixer, Constraints, Core, CoreUObject, EditorFramework, Engine, MovieScene, PropertyPath, SlateCore, TimeManagement.</div></div>
      </div>
    </div>
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Epic 在插件/模块描述里写的职责是：该模块依赖于其他 13 个模块：AnimGraphRuntime、AnimationCore、AssetRegistry、AudioMixer、Constraints、Core、CoreUObject、EditorFramework、Engine、MovieScene、PropertyPath、SlateCore、TimeManagement。</p><p>这是 Runtime 模块，随游戏一起发布，给运行时 C++ 用。</p><p>UBT 声明它还依赖：AnimGraphRuntime, AnimationCore, AssetRegistry, AudioMixer, Constraints, Core, CoreUObject, EditorFramework。这些依赖暗示了它和哪些子系统协作。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Epic’s own description of its job: This module depends on 13 other module(s): AnimGraphRuntime, AnimationCore, AssetRegistry, AudioMixer, Constraints, Core, CoreUObject, EditorFramework, Engine, MovieScene, PropertyPath, SlateCore, TimeManagement.</p><p>This is a Runtime module that ships with the game and is for runtime C++.</p><p>UBT also lists dependencies on: AnimGraphRuntime, AnimationCore, AssetRegistry, AudioMixer, Constraints, Core, CoreUObject, EditorFramework. Those names show which subsystems it talks to.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">MovieSceneTracks</code>（Movie Scene Tracks）：它属于媒体/视频框架（播放器、解码/编码器、Movie、Electra、编解码）。位于 <code class="usage-code">Runtime</code>，构建规则 <code class="usage-code">Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs</code>。直接依赖 8 个模块：<code class="usage-code">AnimGraphRuntime</code>、<code class="usage-code">AnimationCore</code>、<code class="usage-code">AssetRegistry</code>、<code class="usage-code">AudioMixer</code>、<code class="usage-code">Constraints</code> 等。</li><li>部署：<code class="usage-code">MovieSceneTracks</code> 运行时模块，可进游戏包；只在真正调用其 API 的模块里声明依赖。</li><li>怎么用：建 Media Player + Media Source，用 Media Texture 把视频贴到材质/Media Plate 上播放；解码器会接到 Electra/Media Framework。</li><li>依赖：在 <code class="usage-code">YourModule.Build.cs</code> 加入 <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;MovieSceneTracks&quot; });</code>；对外暴露 <code class="usage-code">MovieSceneTracks</code> 类型用 Public，仅内部调用用 Private，然后 Generate Project Files 并编译。</li><li>调用：包含其 <code class="usage-code">Public/</code> 头文件以使用导出类型；模块由引擎/插件系统自动加载，通常无需手动 <code class="usage-code">LoadModulePtr</code>（仅懒加载时才用 <code class="usage-code">FModuleManager::LoadModuleChecked</code>）。</li></ol><p class="usage-note">`MovieSceneTracks`：它属于媒体/视频框架（播放器、解码/编码器、Movie、Electra、编解码）；构建规则 `Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs`，直接依赖 8 个模块。</p></div><div class="lang-content"><ol class="usage-steps"><li><code class="usage-code">MovieSceneTracks</code> (Movie Scene Tracks): it is part of the media/video framework (players, decoders/encoders, Movie, Electra, codecs). Located under <code class="usage-code">Runtime</code>; build rule <code class="usage-code">Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs</code>. It directly depends on 8 modules: <code class="usage-code">AnimGraphRuntime</code>, <code class="usage-code">AnimationCore</code>, <code class="usage-code">AssetRegistry</code>, <code class="usage-code">AudioMixer</code>, <code class="usage-code">Constraints</code> etc.</li><li>Placement: <code class="usage-code">MovieSceneTracks</code> is a runtime module and can ship; depend on it only where you call its API.</li><li>How to use: create a Media Player + Media Source and play via Media Texture on a material/Media Plate; decoders plug into Electra/Media Framework.</li><li>Depend: in <code class="usage-code">YourModule.Build.cs</code> add <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;MovieSceneTracks&quot; });</code>. Use Public when exposing <code class="usage-code">MovieSceneTracks</code> types, Private if only calling it; then Generate Project Files and rebuild.</li><li>Call: include its <code class="usage-code">Public/</code> headers to use exported types; the engine/plugin system loads the module automatically — no manual <code class="usage-code">LoadModulePtr</code> needed (use <code class="usage-code">FModuleManager::LoadModuleChecked</code> only for lazy loading).</li></ol><p class="usage-note">`MovieSceneTracks`: it is part of the media/video framework (players, decoders/encoders, Movie, Electra, codecs); build rule `Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs`; depends on 8 modules.</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card">
      <div class="sidebar-card-title">Dependencies (13)</div>
      <div class="module-item"><span class="dot"></span><span class="name mono">AnimGraphRuntime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AnimationCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AssetRegistry</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AudioMixer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Constraints</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Core</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CoreUObject</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Engine</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieScene</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PropertyPath</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SlateCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TimeManagement</span></div>
    </div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Build rule file</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        <span class="mono">Runtime/MovieSceneTracks/MovieSceneTracks.Build.cs</span>
      </div>
    </div>
  </aside>
</div>
