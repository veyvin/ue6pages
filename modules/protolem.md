---
layout: default
title: ProtoLem
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge" style="background:linear-gradient(135deg,#8A5CF6 0%,#B08BF9 100%);">
      <span>P</span>
    </div>
    <div class="hero-info">
      <div class="hero-subtitle">Module / C++ Build Rule</div>
      <div class="hero-title mono">ProtoLem</div>
      <div class="hero-tags">
        <span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Module</span>
        <span class="chip">extends <span class="mono">ModuleRules</span></span>
        <span class="chip">20 dependencies</span>
      </div>
    </div>
  </div>
  <div class="meta-grid">
    <div class="meta-item"><div class="meta-label">Type</div><div class="meta-value mono">Module</div></div>
    <div class="meta-item"><div class="meta-label">Base</div><div class="meta-value mono">ModuleRules</div></div>
    <div class="meta-item"><div class="meta-label">Dependencies</div><div class="meta-value mono">20</div></div>
    <div class="meta-item"><div class="meta-label">Language</div><div class="meta-value">C# (Build.cs)</div></div>
    <div class="meta-item file-col"><div class="meta-label">File</div><div class="file-path mono">Runtime/Solaris/ProtoLem/ProtoLem.Build.cs</div></div>
  </div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Overview<span class="card-title-cn">概览</span></div>
      <div class="desc-body">
<div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">该模块依赖于其他 20 个模块：AppFramework、ApplicationCore、Core、CoreUObject、DirectoryWatcher、Engine、InputCore、Json、Private、Slate、SlateCore、SolarisBridge、SourceControl、VerseAssist、VerseCompiler、VplTextBuffer、uLangCore、uLangIdeSupport、uLangLSP、uLangUE。</div><div class="lang-content">This module depends on 20 other module(s): AppFramework, ApplicationCore, Core, CoreUObject, DirectoryWatcher, Engine, InputCore, Json, Private, Slate, SlateCore, SolarisBridge, SourceControl, VerseAssist, VerseCompiler, VplTextBuffer, uLangCore, uLangIdeSupport, uLangLSP, uLangUE.</div></div>
      </div>
    </div>
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Epic 在插件/模块描述里写的职责是：该模块依赖于其他 20 个模块：AppFramework、ApplicationCore、Core、CoreUObject、DirectoryWatcher、Engine、InputCore、Json、Private、Slate、SlateCore、SolarisBridge、SourceControl、VerseAssist、VerseCompiler、VplTextBuffer、uLangCore、uLangIdeSupport、uLangLSP、uLangUE。</p><p>Verse 语言/运行时的一块：编译、VM、设备或编辑器支持，服务 UEFN 体验。</p><p>这是 Runtime 模块，随游戏一起发布，给运行时 C++ 用。</p><p>UBT 声明它还依赖：AppFramework, ApplicationCore, Core, CoreUObject, DirectoryWatcher, Engine, InputCore, Json。这些依赖暗示了它和哪些子系统协作。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Epic’s own description of its job: This module depends on 20 other module(s): AppFramework, ApplicationCore, Core, CoreUObject, DirectoryWatcher, Engine, InputCore, Json, Private, Slate, SlateCore, SolarisBridge, SourceControl, VerseAssist, VerseCompiler, VplTextBuffer, uLangCore, uLangIdeSupport, uLangLSP, uLangUE.</p><p>A slice of the Verse language/runtime: compiler, VM, devices, or editor support for UEFN.</p><p>This is a Runtime module that ships with the game and is for runtime C++.</p><p>UBT also lists dependencies on: AppFramework, ApplicationCore, Core, CoreUObject, DirectoryWatcher, Engine, InputCore, Json. Those names show which subsystems it talks to.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">ProtoLem</code>（Proto Lem）：它向其他模块提供 C++ API/功能。位于 <code class="usage-code">Runtime</code>，构建规则 <code class="usage-code">Runtime/Solaris/ProtoLem/ProtoLem.Build.cs</code>。直接依赖 8 个模块：<code class="usage-code">AppFramework</code>、<code class="usage-code">ApplicationCore</code>、<code class="usage-code">Core</code>、<code class="usage-code">CoreUObject</code>、<code class="usage-code">DirectoryWatcher</code> 等。</li><li>部署：<code class="usage-code">ProtoLem</code> 运行时模块，可进游戏包；只在真正调用其 API 的模块里声明依赖。</li><li>怎么用：在需要其类型或函数的模块里声明依赖，然后包含其 Public 头文件。</li><li>依赖：在 <code class="usage-code">YourModule.Build.cs</code> 加入 <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;ProtoLem&quot; });</code>；对外暴露 <code class="usage-code">ProtoLem</code> 类型用 Public，仅内部调用用 Private，然后 Generate Project Files 并编译。</li><li>调用：包含其 <code class="usage-code">Public/</code> 头文件以使用导出类型；模块由引擎/插件系统自动加载，通常无需手动 <code class="usage-code">LoadModulePtr</code>（仅懒加载时才用 <code class="usage-code">FModuleManager::LoadModuleChecked</code>）。</li></ol><p class="usage-note">`ProtoLem`：它向其他模块提供 C++ API/功能；构建规则 `Runtime/Solaris/ProtoLem/ProtoLem.Build.cs`，直接依赖 8 个模块。</p></div><div class="lang-content"><ol class="usage-steps"><li><code class="usage-code">ProtoLem</code> (Proto Lem): it exposes C++ API/functionality to other modules. Located under <code class="usage-code">Runtime</code>; build rule <code class="usage-code">Runtime/Solaris/ProtoLem/ProtoLem.Build.cs</code>. It directly depends on 8 modules: <code class="usage-code">AppFramework</code>, <code class="usage-code">ApplicationCore</code>, <code class="usage-code">Core</code>, <code class="usage-code">CoreUObject</code>, <code class="usage-code">DirectoryWatcher</code> etc.</li><li>Placement: <code class="usage-code">ProtoLem</code> is a runtime module and can ship; depend on it only where you call its API.</li><li>How to use: declare a dependency from the module that needs its types and include its Public headers.</li><li>Depend: in <code class="usage-code">YourModule.Build.cs</code> add <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;ProtoLem&quot; });</code>. Use Public when exposing <code class="usage-code">ProtoLem</code> types, Private if only calling it; then Generate Project Files and rebuild.</li><li>Call: include its <code class="usage-code">Public/</code> headers to use exported types; the engine/plugin system loads the module automatically — no manual <code class="usage-code">LoadModulePtr</code> needed (use <code class="usage-code">FModuleManager::LoadModuleChecked</code> only for lazy loading).</li></ol><p class="usage-note">`ProtoLem`: it exposes C++ API/functionality to other modules; build rule `Runtime/Solaris/ProtoLem/ProtoLem.Build.cs`; depends on 8 modules.</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card">
      <div class="sidebar-card-title">Dependencies (20)</div>
      <div class="module-item"><span class="dot"></span><span class="name mono">AppFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ApplicationCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Core</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CoreUObject</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DirectoryWatcher</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Engine</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InputCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Json</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Private</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Slate</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SlateCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SolarisBridge</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SourceControl</span></div><div class="module-item"><span class="dot"></span><span class="name mono">VerseAssist</span></div><div class="module-item"><span class="dot"></span><span class="name mono">VerseCompiler</span></div><div class="module-item"><span class="dot"></span><span class="name mono">VplTextBuffer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangIdeSupport</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangLSP</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangUE</span></div>
    </div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Build rule file</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        <span class="mono">Runtime/Solaris/ProtoLem/ProtoLem.Build.cs</span>
      </div>
    </div>
  </aside>
</div>
