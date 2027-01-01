---
layout: default
title: DetailCustomizations
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge" style="background:linear-gradient(135deg,#8A5CF6 0%,#B08BF9 100%);">
      <span>D</span>
    </div>
    <div class="hero-info">
      <div class="hero-subtitle">Module / C++ Build Rule</div>
      <div class="hero-title mono">DetailCustomizations</div>
      <div class="hero-tags">
        <span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Module</span>
        <span class="chip">extends <span class="mono">ModuleRules</span></span>
        <span class="chip">62 dependencies</span>
      </div>
    </div>
  </div>
  <div class="meta-grid">
    <div class="meta-item"><div class="meta-label">Type</div><div class="meta-value mono">Module</div></div>
    <div class="meta-item"><div class="meta-label">Base</div><div class="meta-value mono">ModuleRules</div></div>
    <div class="meta-item"><div class="meta-label">Dependencies</div><div class="meta-value mono">62</div></div>
    <div class="meta-item"><div class="meta-label">Language</div><div class="meta-value">C# (Build.cs)</div></div>
    <div class="meta-item file-col"><div class="meta-label">File</div><div class="file-path mono">Editor/DetailCustomizations/DetailCustomizations.Build.cs</div></div>
  </div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Overview<span class="card-title-cn">概览</span></div>
      <div class="desc-body">
<div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">该模块依赖于 62 个其他模块：AIModule、AdvancedPreviewScene、AdvancedWidgets、AnimGraph、AppFramework、ApplicationCore、AudioEditor、AudioSettingsEditor、BlueprintGraph、CinematicCamera、ClassViewer、ComponentVisualizers、ContentBrowser、Core、CoreUObject、DataTableEditor、DesktopPlatform、DesktopWidgets、DeveloperToolSettings、EditorFramework、EditorViewport、EditorWidgets、Engine、ExternalImagePicker、 GraphEditor、HardwareTargeting、HeadMountedDisplay、InputCore、InternationalizationSettings、Json、JsonUtilities、Kismet、KismetWidgets、Landscape、LevelEditor、LevelSequence、MaterialEditor、MoviePlayer、MovieScene、MovieSceneCapture、MovieSceneTools、MovieSceneTracks、NavigationSystem、PhysicsCore、PropertyEditor、RHI、RenderCore、Sequencer、SettingsEditor、 ShaderPlatformConfigEditor、SharedSettingsWidgets、SkeletonEditor、Slate、SlateCore、SourceCodeAccess、SourceControl、TargetPlatform、TimeManagement、ToolMenus、ToolWidgets、UnrealEd、VirtualTexturingEditor。</div><div class="lang-content">This module depends on 62 other module(s): AIModule, AdvancedPreviewScene, AdvancedWidgets, AnimGraph, AppFramework, ApplicationCore, AudioEditor, AudioSettingsEditor, BlueprintGraph, CinematicCamera, ClassViewer, ComponentVisualizers, ContentBrowser, Core, CoreUObject, DataTableEditor, DesktopPlatform, DesktopWidgets, DeveloperToolSettings, EditorFramework, EditorViewport, EditorWidgets, Engine, ExternalImagePicker, GraphEditor, HardwareTargeting, HeadMountedDisplay, InputCore, InternationalizationSettings, Json, JsonUtilities, Kismet, KismetWidgets, Landscape, LevelEditor, LevelSequence, MaterialEditor, MoviePlayer, MovieScene, MovieSceneCapture, MovieSceneTools, MovieSceneTracks, NavigationSystem, PhysicsCore, PropertyEditor, RHI, RenderCore, Sequencer, SettingsEditor, ShaderPlatformConfigEditor, SharedSettingsWidgets, SkeletonEditor, Slate, SlateCore, SourceCodeAccess, SourceControl, TargetPlatform, TimeManagement, ToolMenus, ToolWidgets, UnrealEd, VirtualTexturingEditor.</div></div>
      </div>
    </div>
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Epic 在插件/模块描述里写的职责是：该模块依赖于 62 个其他模块：AIModule、AdvancedPreviewScene、AdvancedWidgets、AnimGraph、AppFramework、ApplicationCore、AudioEditor、AudioSettingsEditor、BlueprintGraph、CinematicCamera、ClassViewer、ComponentVisualizers、ContentBrowser、Core、CoreUObject、DataTableEditor、DesktopPlatform、DesktopWidgets、DeveloperToolSettings、EditorFramework、EditorViewport、EditorWidgets、Engine、ExternalImagePicker、 GraphEditor、HardwareTargeting、HeadMountedDisplay、InputCore、InternationalizationSettings、Json、JsonUtilities、Kismet、KismetWidgets、Landscape、LevelEditor、LevelSequence、MaterialEditor、MoviePlayer、MovieScene、MovieSceneCapture、MovieSceneTools、MovieSceneTracks、NavigationSystem、PhysicsCore、PropertyEditor、RHI、RenderCore、Sequencer、SettingsEditor、 ShaderPlatformConfigEditor、SharedSettingsWidgets、SkeletonEditor、Slate、SlateCore、SourceCodeAccess、SourceControl、TargetPlatform、TimeManagement、ToolMenus、ToolWidgets、UnrealEd、VirtualTexturingEditor。</p><p>Toolset：给编辑器里的 AI 助手或自动化准备的只读/只写工具，一般不进 Shipping 游戏。</p><p>这是 Editor 模块，只在编辑器进程加载，不能链进 Game Target。</p><p>UBT 声明它还依赖：AIModule, AdvancedPreviewScene, AdvancedWidgets, AnimGraph, AppFramework, ApplicationCore, AudioEditor, AudioSettingsEditor。这些依赖暗示了它和哪些子系统协作。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Epic’s own description of its job: This module depends on 62 other module(s): AIModule, AdvancedPreviewScene, AdvancedWidgets, AnimGraph, AppFramework, ApplicationCore, AudioEditor, AudioSettingsEditor, BlueprintGraph, CinematicCamera, ClassViewer, ComponentVisualizers, ContentBrowser, Core, CoreUObject, DataTableEditor, DesktopPlatform, DesktopWidgets, DeveloperToolSettings, EditorFramework, EditorViewport, EditorWidgets, Engine, ExternalImagePicker, GraphEditor, HardwareTargeting, HeadMountedDisplay, InputCore, InternationalizationSettings, Json, JsonUtilities, Kismet, KismetWidgets, Landscape, LevelEditor, LevelSequence, MaterialEditor, MoviePlayer, MovieScene, MovieSceneCapture, MovieSceneTools, MovieSceneTracks, NavigationSystem, PhysicsCore, PropertyEditor, RHI, RenderCore, Sequencer, SettingsEditor, ShaderPlatformConfigEditor, SharedSettingsWidgets, SkeletonEditor, Slate, SlateCore, SourceCodeAccess, SourceControl, TargetPlatform, TimeManagement, ToolMenus, ToolWidgets, UnrealEd, VirtualTexturingEditor.</p><p>Toolset: read/write tools for the in-editor AI assistant or automation — not a shipping game feature.</p><p>This is an Editor module, loaded only in the editor process — do not link it into a Game target.</p><p>UBT also lists dependencies on: AIModule, AdvancedPreviewScene, AdvancedWidgets, AnimGraph, AppFramework, ApplicationCore, AudioEditor, AudioSettingsEditor. Those names show which subsystems it talks to.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">DetailCustomizations</code>（Detail Customizations）：它是编辑器侧工具模块（编辑器 UI、面板、细节定制、资产编辑器）。位于 <code class="usage-code">Editor</code>，构建规则 <code class="usage-code">Editor/DetailCustomizations/DetailCustomizations.Build.cs</code>。直接依赖 8 个模块：<code class="usage-code">AIModule</code>、<code class="usage-code">AdvancedPreviewScene</code>、<code class="usage-code">AdvancedWidgets</code>、<code class="usage-code">AnimGraph</code>、<code class="usage-code">AppFramework</code> 等。</li><li>部署：<code class="usage-code">DetailCustomizations</code> 编辑器模块，只能写进 *Editor.Build.cs 或编辑器插件，加进 Game Target 会链接失败。</li><li>怎么用：仅编辑器使用，写进 *Editor.Build.cs；重启后在 Window/Tools 菜单或资产编辑器里找对应面板。</li><li>依赖：在 <code class="usage-code">YourModule.Build.cs</code> 加入 <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;DetailCustomizations&quot; });</code>；对外暴露 <code class="usage-code">DetailCustomizations</code> 类型用 Public，仅内部调用用 Private，然后 Generate Project Files 并编译。</li><li>调用：包含其 <code class="usage-code">Public/</code> 头文件以使用导出类型；模块由引擎/插件系统自动加载，通常无需手动 <code class="usage-code">LoadModulePtr</code>（仅懒加载时才用 <code class="usage-code">FModuleManager::LoadModuleChecked</code>）。</li></ol><p class="usage-note">`DetailCustomizations`：它是编辑器侧工具模块（编辑器 UI、面板、细节定制、资产编辑器）；构建规则 `Editor/DetailCustomizations/DetailCustomizations.Build.cs`，直接依赖 8 个模块。</p></div><div class="lang-content"><ol class="usage-steps"><li><code class="usage-code">DetailCustomizations</code> (Detail Customizations): it is an editor-side tool module (editor UI, panels, detail customization, asset editors). Located under <code class="usage-code">Editor</code>; build rule <code class="usage-code">Editor/DetailCustomizations/DetailCustomizations.Build.cs</code>. It directly depends on 8 modules: <code class="usage-code">AIModule</code>, <code class="usage-code">AdvancedPreviewScene</code>, <code class="usage-code">AdvancedWidgets</code>, <code class="usage-code">AnimGraph</code>, <code class="usage-code">AppFramework</code> etc.</li><li>Placement: <code class="usage-code">DetailCustomizations</code> is a editor-only; put it in *Editor.Build.cs or an editor plugin — never a Game target.</li><li>How to use: editor-only; put it in *Editor.Build.cs. After restart, find the panel under Window/Tools or in the relevant asset editor.</li><li>Depend: in <code class="usage-code">YourModule.Build.cs</code> add <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;DetailCustomizations&quot; });</code>. Use Public when exposing <code class="usage-code">DetailCustomizations</code> types, Private if only calling it; then Generate Project Files and rebuild.</li><li>Call: include its <code class="usage-code">Public/</code> headers to use exported types; the engine/plugin system loads the module automatically — no manual <code class="usage-code">LoadModulePtr</code> needed (use <code class="usage-code">FModuleManager::LoadModuleChecked</code> only for lazy loading).</li></ol><p class="usage-note">`DetailCustomizations`: it is an editor-side tool module (editor UI, panels, detail customization, asset editors); build rule `Editor/DetailCustomizations/DetailCustomizations.Build.cs`; depends on 8 modules.</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card">
      <div class="sidebar-card-title">Dependencies (62)</div>
      <div class="module-item"><span class="dot"></span><span class="name mono">AIModule</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AdvancedPreviewScene</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AdvancedWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AnimGraph</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AppFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ApplicationCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AudioEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AudioSettingsEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">BlueprintGraph</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CinematicCamera</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ClassViewer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ComponentVisualizers</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ContentBrowser</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Core</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CoreUObject</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DataTableEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DesktopPlatform</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DesktopWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DeveloperToolSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorViewport</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Engine</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ExternalImagePicker</span></div><div class="module-item"><span class="dot"></span><span class="name mono">GraphEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">HardwareTargeting</span></div><div class="module-item"><span class="dot"></span><span class="name mono">HeadMountedDisplay</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InputCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InternationalizationSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Json</span></div><div class="module-item"><span class="dot"></span><span class="name mono">JsonUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Kismet</span></div><div class="module-item"><span class="dot"></span><span class="name mono">KismetWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Landscape</span></div><div class="module-item"><span class="dot"></span><span class="name mono">LevelEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">LevelSequence</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MaterialEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MoviePlayer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieScene</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieSceneCapture</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieSceneTools</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieSceneTracks</span></div><div class="module-item"><span class="dot"></span><span class="name mono">NavigationSystem</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PhysicsCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PropertyEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">RHI</span></div><div class="module-item"><span class="dot"></span><span class="name mono">RenderCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Sequencer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SettingsEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ShaderPlatformConfigEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SharedSettingsWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SkeletonEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Slate</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SlateCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SourceCodeAccess</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SourceControl</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TargetPlatform</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TimeManagement</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ToolMenus</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ToolWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">UnrealEd</span></div><div class="module-item"><span class="dot"></span><span class="name mono">VirtualTexturingEditor</span></div>
    </div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Build rule file</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        <span class="mono">Editor/DetailCustomizations/DetailCustomizations.Build.cs</span>
      </div>
    </div>
  </aside>
</div>
