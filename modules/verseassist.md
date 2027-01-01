---
layout: default
title: VerseAssist
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge" style="background:linear-gradient(135deg,#8A5CF6 0%,#B08BF9 100%);">
      <span>V</span>
    </div>
    <div class="hero-info">
      <div class="hero-subtitle">Module / C++ Build Rule</div>
      <div class="hero-title mono">VerseAssist</div>
      <div class="hero-tags">
        <span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Module</span>
        <span class="chip">extends <span class="mono">ModuleRules</span></span>
        <span class="chip">5 dependencies</span>
      </div>
    </div>
  </div>
  <div class="meta-grid">
    <div class="meta-item"><div class="meta-label">Type</div><div class="meta-value mono">Module</div></div>
    <div class="meta-item"><div class="meta-label">Base</div><div class="meta-value mono">ModuleRules</div></div>
    <div class="meta-item"><div class="meta-label">Dependencies</div><div class="meta-value mono">5</div></div>
    <div class="meta-item"><div class="meta-label">Language</div><div class="meta-value">C# (Build.cs)</div></div>
    <div class="meta-item file-col"><div class="meta-label">File</div><div class="file-path mono">Runtime/Solaris/VerseAssist/VerseAssist.Build.cs</div></div>
  </div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Overview<span class="card-title-cn">概览</span></div>
      <div class="desc-body">
<div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">该模块依赖于其他 5 个模块：Core、VerseCompiler、uLangCore、uLangJSON、uLangLSP。</div><div class="lang-content">This module depends on 5 other module(s): Core, VerseCompiler, uLangCore, uLangJSON, uLangLSP.</div></div>
      </div>
    </div>
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Verse 是面向 UEFN / Fortnite 体验的脚本语言与运行时。这组插件提供编译、虚拟机、设备 API 与编辑器集成，不是传统蓝图游戏的必选项。</p><p>这是 Runtime 模块，随游戏一起发布，给运行时 C++ 用。</p><p>UBT 声明它还依赖：Core, VerseCompiler, uLangCore, uLangJSON, uLangLSP。这些依赖暗示了它和哪些子系统协作。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Verse is the scripting language and runtime for UEFN / Fortnite experiences. These plugins provide the compiler, VM, device APIs, and editor integration — not required for classic Blueprint games.</p><p>This is a Runtime module that ships with the game and is for runtime C++.</p><p>UBT also lists dependencies on: Core, VerseCompiler, uLangCore, uLangJSON, uLangLSP. Those names show which subsystems it talks to.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">VerseAssist</code>（Verse Assist）：它属于 Verse 脚本运行时（面向 UEFN/Fortnite 体验）。位于 <code class="usage-code">Runtime</code>，构建规则 <code class="usage-code">Runtime/Solaris/VerseAssist/VerseAssist.Build.cs</code>。直接依赖 5 个模块：<code class="usage-code">Core</code>、<code class="usage-code">VerseCompiler</code>、<code class="usage-code">uLangCore</code>、<code class="usage-code">uLangJSON</code>、<code class="usage-code">uLangLSP</code>。</li><li>部署：<code class="usage-code">VerseAssist</code> 运行时模块，可进游戏包；只在真正调用其 API 的模块里声明依赖。</li><li>怎么用：在 Verse 项目/设备里调用其 API；改完 Verse 代码后编译并推到会话。</li><li>依赖：在 <code class="usage-code">YourModule.Build.cs</code> 加入 <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;VerseAssist&quot; });</code>；对外暴露 <code class="usage-code">VerseAssist</code> 类型用 Public，仅内部调用用 Private，然后 Generate Project Files 并编译。</li><li>调用：包含其 <code class="usage-code">Public/</code> 头文件以使用导出类型；模块由引擎/插件系统自动加载，通常无需手动 <code class="usage-code">LoadModulePtr</code>（仅懒加载时才用 <code class="usage-code">FModuleManager::LoadModuleChecked</code>）。</li></ol><p class="usage-note">`VerseAssist`：它属于 Verse 脚本运行时（面向 UEFN/Fortnite 体验）；构建规则 `Runtime/Solaris/VerseAssist/VerseAssist.Build.cs`，直接依赖 5 个模块。</p></div><div class="lang-content"><ol class="usage-steps"><li><code class="usage-code">VerseAssist</code> (Verse Assist): it is part of the Verse scripting runtime (for UEFN/Fortnite experiences). Located under <code class="usage-code">Runtime</code>; build rule <code class="usage-code">Runtime/Solaris/VerseAssist/VerseAssist.Build.cs</code>. It directly depends on 5 modules: <code class="usage-code">Core</code>, <code class="usage-code">VerseCompiler</code>, <code class="usage-code">uLangCore</code>, <code class="usage-code">uLangJSON</code>, <code class="usage-code">uLangLSP</code>.</li><li>Placement: <code class="usage-code">VerseAssist</code> is a runtime module and can ship; depend on it only where you call its API.</li><li>How to use: call its API from Verse projects/devices; compile Verse and push to the session after edits.</li><li>Depend: in <code class="usage-code">YourModule.Build.cs</code> add <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;VerseAssist&quot; });</code>. Use Public when exposing <code class="usage-code">VerseAssist</code> types, Private if only calling it; then Generate Project Files and rebuild.</li><li>Call: include its <code class="usage-code">Public/</code> headers to use exported types; the engine/plugin system loads the module automatically — no manual <code class="usage-code">LoadModulePtr</code> needed (use <code class="usage-code">FModuleManager::LoadModuleChecked</code> only for lazy loading).</li></ol><p class="usage-note">`VerseAssist`: it is part of the Verse scripting runtime (for UEFN/Fortnite experiences); build rule `Runtime/Solaris/VerseAssist/VerseAssist.Build.cs`; depends on 5 modules.</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card">
      <div class="sidebar-card-title">Dependencies (5)</div>
      <div class="module-item"><span class="dot"></span><span class="name mono">Core</span></div><div class="module-item"><span class="dot"></span><span class="name mono">VerseCompiler</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangJSON</span></div><div class="module-item"><span class="dot"></span><span class="name mono">uLangLSP</span></div>
    </div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Build rule file</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        <span class="mono">Runtime/Solaris/VerseAssist/VerseAssist.Build.cs</span>
      </div>
    </div>
  </aside>
</div>
