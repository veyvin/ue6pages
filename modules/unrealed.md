---
layout: default
title: UnrealEd
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge" style="background:linear-gradient(135deg,#8A5CF6 0%,#B08BF9 100%);">
      <span>U</span>
    </div>
    <div class="hero-info">
      <div class="hero-subtitle">Module / C++ Build Rule</div>
      <div class="hero-title mono">UnrealEd</div>
      <div class="hero-tags">
        <span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Module</span>
        <span class="chip">extends <span class="mono">ModuleRules</span></span>
        <span class="chip">118 dependencies</span>
      </div>
    </div>
  </div>
  <div class="meta-grid">
    <div class="meta-item"><div class="meta-label">Type</div><div class="meta-value mono">Module</div></div>
    <div class="meta-item"><div class="meta-label">Base</div><div class="meta-value mono">ModuleRules</div></div>
    <div class="meta-item"><div class="meta-label">Dependencies</div><div class="meta-value mono">118</div></div>
    <div class="meta-item"><div class="meta-label">Language</div><div class="meta-value">C# (Build.cs)</div></div>
    <div class="meta-item file-col"><div class="meta-label">File</div><div class="file-path mono">Editor/UnrealEd/UnrealEd.Build.cs</div></div>
  </div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Overview<span class="card-title-cn">概览</span></div>
      <div class="desc-body">
<div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">该模块依赖于 118 个其他模块：ASDCore、AddContentDialog、Analytics、AnalyticsET、AnimGraphRuntime、AppFramework、ApplicationCore、AssetDefinition、AssetRegistry、AssetTagsEditor、AudioMixerCore、AudioMixerXAudio2、AutoRTFM、AutomationController、BSPUtils、BuildSettings、CinematicCamera、ClothingSystemRuntimeCommon、ClothingSystemRuntimeInterface、CommonMenuExtensions、 CookMetadata、CookOnTheFly、CookOnTheFlyNetServer、核心、CoreUObject、CurveEditor、DerivedDataCache、DesktopPlatform、DeveloperSettings、DeveloperToolSettings、DirectoryWatcher、文档、EditorFramework、EditorInteractiveToolsFramework、EditorStyle、EditorSubsystem、EditorViewport、EditorWidgets、引擎、EngineSettings、FieldNotification、Foliage、FreeImage、GameplayMediaEncoder、GameplayTasks、GeometryCore、 HTTP、HeadMountedDisplay、HierarchicalLODUtilities、IESFile、ISMPool、ImageCore、ImageWrapper、ImageWriteQueue、InputCore、InteractiveToolsFramework、InteractiveVisualizers、InterchangeCore、InterchangeEngine、IoStoreUtilities、Json、JsonObjectGraph、JsonUtilities、景观、LauncherPlatform、LauncherServices、LevelSequence、本地化、MaterialBaking、MaterialShaderQualitySettings、 MaterialUtilities、MeshDescription、MeshUtilitiesCommon、MessageLog、ModelessTools、MovieScene、MovieSceneTracks、NavigationSystem、Navmesh、NetworkFileSystem、PakFile、PakFileUtilities、PhysicsUtilities、项目、PropertyEditor、RHI、RawMesh、RenderCore、渲染器、SandboxFile、ScriptDisassembler、SkeletalMeshDescription、SkeletalMeshUtilitiesCommon、Slate、 SlateCore、Sockets、SourceControl、StaticMeshDescription、SubobjectDataInterface、SwarmInterface、TargetDeviceServices、TargetPlatform、TextureUtilitiesCommon、TimeManagement、ToolMenus、ToolWidgets、TraceAnalysis、TraceLog、TraceServices、TypedElementFramework、TypedElementRuntime、UMG、UncontrolChangelists、UnrealEdMessages、ViewportPanelStyle、WidgetRegistration、WindowsPlatformFeatures、禅宗。</div><div class="lang-content">This module depends on 118 other module(s): ASDCore, AddContentDialog, Analytics, AnalyticsET, AnimGraphRuntime, AppFramework, ApplicationCore, AssetDefinition, AssetRegistry, AssetTagsEditor, AudioMixerCore, AudioMixerXAudio2, AutoRTFM, AutomationController, BSPUtils, BuildSettings, CinematicCamera, ClothingSystemRuntimeCommon, ClothingSystemRuntimeInterface, CommonMenuExtensions, CookMetadata, CookOnTheFly, CookOnTheFlyNetServer, Core, CoreUObject, CurveEditor, DerivedDataCache, DesktopPlatform, DeveloperSettings, DeveloperToolSettings, DirectoryWatcher, Documentation, EditorFramework, EditorInteractiveToolsFramework, EditorStyle, EditorSubsystem, EditorViewport, EditorWidgets, Engine, EngineSettings, FieldNotification, Foliage, FreeImage, GameplayMediaEncoder, GameplayTasks, GeometryCore, HTTP, HeadMountedDisplay, HierarchicalLODUtilities, IESFile, ISMPool, ImageCore, ImageWrapper, ImageWriteQueue, InputCore, InteractiveToolsFramework, InteractiveVisualizers, InterchangeCore, InterchangeEngine, IoStoreUtilities, Json, JsonObjectGraph, JsonUtilities, Landscape, LauncherPlatform, LauncherServices, LevelSequence, Localization, MaterialBaking, MaterialShaderQualitySettings, MaterialUtilities, MeshDescription, MeshUtilitiesCommon, MessageLog, ModelessTools, MovieScene, MovieSceneTracks, NavigationSystem, Navmesh, NetworkFileSystem, PakFile, PakFileUtilities, PhysicsUtilities, Projects, PropertyEditor, RHI, RawMesh, RenderCore, Renderer, SandboxFile, ScriptDisassembler, SkeletalMeshDescription, SkeletalMeshUtilitiesCommon, Slate, SlateCore, Sockets, SourceControl, StaticMeshDescription, SubobjectDataInterface, SwarmInterface, TargetDeviceServices, TargetPlatform, TextureUtilitiesCommon, TimeManagement, ToolMenus, ToolWidgets, TraceAnalysis, TraceLog, TraceServices, TypedElementFramework, TypedElementRuntime, UMG, UncontrolledChangelists, UnrealEdMessages, ViewportPanelStyle, WidgetRegistration, WindowsPlatformFeatures, Zen.</div></div>
      </div>
    </div>
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Epic 在插件/模块描述里写的职责是：该模块依赖于 118 个其他模块：ASDCore、AddContentDialog、Analytics、AnalyticsET、AnimGraphRuntime、AppFramework、ApplicationCore、AssetDefinition、AssetRegistry、AssetTagsEditor、AudioMixerCore、AudioMixerXAudio2、AutoRTFM、AutomationController、BSPUtils、BuildSettings、CinematicCamera、ClothingSystemRuntimeCommon、ClothingSystemRuntimeInterface、CommonMenuExtensions、 CookMetadata、CookOnTheFly、CookOnTheFlyNetServer、核心、CoreUObject、CurveEditor、DerivedDataCache、DesktopPlatform、DeveloperSettings、DeveloperToolSettings、DirectoryWatcher、文档、EditorFramework、EditorInteractiveToolsFramework、EditorStyle、EditorSubsystem、EditorViewport、EditorWidgets、引擎、EngineSettings、FieldNotification、Foliage、FreeImage、GameplayMediaEncoder、GameplayTasks、GeometryCore、 HTTP、HeadMountedDisplay、HierarchicalLODUtilities、IESFile、ISMPool、ImageCore、ImageWrapper、ImageWriteQueue、InputCore、InteractiveToolsFramework、InteractiveVisualizers、InterchangeCore、InterchangeEngine、IoStoreUtilities、Json、JsonObjectGraph、JsonUtilities、景观、LauncherPlatform、LauncherServices、LevelSequence、本地化、MaterialBaking、MaterialShaderQualitySettings、 MaterialUtilities、MeshDescription、MeshUtilitiesCommon、MessageLog、ModelessTools、MovieScene、MovieSceneTracks、NavigationSystem、Navmesh、NetworkFileSystem、PakFile、PakFileUtilities、PhysicsUtilities、项目、PropertyEditor、RHI、RawMesh、RenderCore、渲染器、SandboxFile、ScriptDisassembler、SkeletalMeshDescription、SkeletalMeshUtilitiesCommon、Slate、 SlateCore、Sockets、SourceControl、StaticMeshDescription、SubobjectDataInterface、SwarmInterface、TargetDeviceServices、TargetPlatform、TextureUtilitiesCommon、TimeManagement、ToolMenus、ToolWidgets、TraceAnalysis、TraceLog、TraceServices、TypedElementFramework、TypedElementRuntime、UMG、UncontrolChangelists、UnrealEdMessages、ViewportPanelStyle、WidgetRegistration、WindowsPlatformFeatures、禅宗。</p><p>Insights/Trace 家族：采集或可视化一类性能数据（CPU、渲染、IO、网络），在 Unreal Insights 里看。</p><p>这是 Editor 模块，只在编辑器进程加载，不能链进 Game Target。</p><p>UBT 声明它还依赖：ASDCore, AddContentDialog, Analytics, AnalyticsET, AnimGraphRuntime, AppFramework, ApplicationCore, AssetDefinition。这些依赖暗示了它和哪些子系统协作。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Epic’s own description of its job: This module depends on 118 other module(s): ASDCore, AddContentDialog, Analytics, AnalyticsET, AnimGraphRuntime, AppFramework, ApplicationCore, AssetDefinition, AssetRegistry, AssetTagsEditor, AudioMixerCore, AudioMixerXAudio2, AutoRTFM, AutomationController, BSPUtils, BuildSettings, CinematicCamera, ClothingSystemRuntimeCommon, ClothingSystemRuntimeInterface, CommonMenuExtensions, CookMetadata, CookOnTheFly, CookOnTheFlyNetServer, Core, CoreUObject, CurveEditor, DerivedDataCache, DesktopPlatform, DeveloperSettings, DeveloperToolSettings, DirectoryWatcher, Documentation, EditorFramework, EditorInteractiveToolsFramework, EditorStyle, EditorSubsystem, EditorViewport, EditorWidgets, Engine, EngineSettings, FieldNotification, Foliage, FreeImage, GameplayMediaEncoder, GameplayTasks, GeometryCore, HTTP, HeadMountedDisplay, HierarchicalLODUtilities, IESFile, ISMPool, ImageCore, ImageWrapper, ImageWriteQueue, InputCore, InteractiveToolsFramework, InteractiveVisualizers, InterchangeCore, InterchangeEngine, IoStoreUtilities, Json, JsonObjectGraph, JsonUtilities, Landscape, LauncherPlatform, LauncherServices, LevelSequence, Localization, MaterialBaking, MaterialShaderQualitySettings, MaterialUtilities, MeshDescription, MeshUtilitiesCommon, MessageLog, ModelessTools, MovieScene, MovieSceneTracks, NavigationSystem, Navmesh, NetworkFileSystem, PakFile, PakFileUtilities, PhysicsUtilities, Projects, PropertyEditor, RHI, RawMesh, RenderCore, Renderer, SandboxFile, ScriptDisassembler, SkeletalMeshDescription, SkeletalMeshUtilitiesCommon, Slate, SlateCore, Sockets, SourceControl, StaticMeshDescription, SubobjectDataInterface, SwarmInterface, TargetDeviceServices, TargetPlatform, TextureUtilitiesCommon, TimeManagement, ToolMenus, ToolWidgets, TraceAnalysis, TraceLog, TraceServices, TypedElementFramework, TypedElementRuntime, UMG, UncontrolledChangelists, UnrealEdMessages, ViewportPanelStyle, WidgetRegistration, WindowsPlatformFeatures, Zen.</p><p>Insights/Trace family: records or visualizes a class of perf data (CPU, GPU, IO, net) in Unreal Insights.</p><p>This is an Editor module, loaded only in the editor process — do not link it into a Game target.</p><p>UBT also lists dependencies on: ASDCore, AddContentDialog, Analytics, AnalyticsET, AnimGraphRuntime, AppFramework, ApplicationCore, AssetDefinition. Those names show which subsystems it talks to.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">UnrealEd</code>（Unreal Ed）：它是编辑器侧工具模块（编辑器 UI、面板、细节定制、资产编辑器）。位于 <code class="usage-code">Editor</code>，构建规则 <code class="usage-code">Editor/UnrealEd/UnrealEd.Build.cs</code>。直接依赖 8 个模块：<code class="usage-code">ASDCore</code>、<code class="usage-code">AddContentDialog</code>、<code class="usage-code">Analytics</code>、<code class="usage-code">AnalyticsET</code>、<code class="usage-code">AnimGraphRuntime</code> 等。</li><li>部署：<code class="usage-code">UnrealEd</code> 编辑器模块，只能写进 *Editor.Build.cs 或编辑器插件，加进 Game Target 会链接失败。</li><li>怎么用：仅编辑器使用，写进 *Editor.Build.cs；重启后在 Window/Tools 菜单或资产编辑器里找对应面板。</li><li>依赖：在 <code class="usage-code">YourModule.Build.cs</code> 加入 <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;UnrealEd&quot; });</code>；对外暴露 <code class="usage-code">UnrealEd</code> 类型用 Public，仅内部调用用 Private，然后 Generate Project Files 并编译。</li><li>调用：包含其 <code class="usage-code">Public/</code> 头文件以使用导出类型；模块由引擎/插件系统自动加载，通常无需手动 <code class="usage-code">LoadModulePtr</code>（仅懒加载时才用 <code class="usage-code">FModuleManager::LoadModuleChecked</code>）。</li></ol><p class="usage-note">`UnrealEd`：它是编辑器侧工具模块（编辑器 UI、面板、细节定制、资产编辑器）；构建规则 `Editor/UnrealEd/UnrealEd.Build.cs`，直接依赖 8 个模块。</p></div><div class="lang-content"><ol class="usage-steps"><li><code class="usage-code">UnrealEd</code> (Unreal Ed): it is an editor-side tool module (editor UI, panels, detail customization, asset editors). Located under <code class="usage-code">Editor</code>; build rule <code class="usage-code">Editor/UnrealEd/UnrealEd.Build.cs</code>. It directly depends on 8 modules: <code class="usage-code">ASDCore</code>, <code class="usage-code">AddContentDialog</code>, <code class="usage-code">Analytics</code>, <code class="usage-code">AnalyticsET</code>, <code class="usage-code">AnimGraphRuntime</code> etc.</li><li>Placement: <code class="usage-code">UnrealEd</code> is a editor-only; put it in *Editor.Build.cs or an editor plugin — never a Game target.</li><li>How to use: editor-only; put it in *Editor.Build.cs. After restart, find the panel under Window/Tools or in the relevant asset editor.</li><li>Depend: in <code class="usage-code">YourModule.Build.cs</code> add <code class="usage-code">PublicDependencyModuleNames.AddRange(new string[] { &quot;UnrealEd&quot; });</code>. Use Public when exposing <code class="usage-code">UnrealEd</code> types, Private if only calling it; then Generate Project Files and rebuild.</li><li>Call: include its <code class="usage-code">Public/</code> headers to use exported types; the engine/plugin system loads the module automatically — no manual <code class="usage-code">LoadModulePtr</code> needed (use <code class="usage-code">FModuleManager::LoadModuleChecked</code> only for lazy loading).</li></ol><p class="usage-note">`UnrealEd`: it is an editor-side tool module (editor UI, panels, detail customization, asset editors); build rule `Editor/UnrealEd/UnrealEd.Build.cs`; depends on 8 modules.</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card">
      <div class="sidebar-card-title">Dependencies (118)</div>
      <div class="module-item"><span class="dot"></span><span class="name mono">ASDCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AddContentDialog</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Analytics</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AnalyticsET</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AnimGraphRuntime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AppFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ApplicationCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AssetDefinition</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AssetRegistry</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AssetTagsEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AudioMixerCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AudioMixerXAudio2</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AutoRTFM</span></div><div class="module-item"><span class="dot"></span><span class="name mono">AutomationController</span></div><div class="module-item"><span class="dot"></span><span class="name mono">BSPUtils</span></div><div class="module-item"><span class="dot"></span><span class="name mono">BuildSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CinematicCamera</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ClothingSystemRuntimeCommon</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ClothingSystemRuntimeInterface</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CommonMenuExtensions</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CookMetadata</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CookOnTheFly</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CookOnTheFlyNetServer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Core</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CoreUObject</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CurveEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DerivedDataCache</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DesktopPlatform</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DeveloperSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DeveloperToolSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">DirectoryWatcher</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Documentation</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorInteractiveToolsFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorStyle</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorSubsystem</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorViewport</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EditorWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Engine</span></div><div class="module-item"><span class="dot"></span><span class="name mono">EngineSettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">FieldNotification</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Foliage</span></div><div class="module-item"><span class="dot"></span><span class="name mono">FreeImage</span></div><div class="module-item"><span class="dot"></span><span class="name mono">GameplayMediaEncoder</span></div><div class="module-item"><span class="dot"></span><span class="name mono">GameplayTasks</span></div><div class="module-item"><span class="dot"></span><span class="name mono">GeometryCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">HTTP</span></div><div class="module-item"><span class="dot"></span><span class="name mono">HeadMountedDisplay</span></div><div class="module-item"><span class="dot"></span><span class="name mono">HierarchicalLODUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">IESFile</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ISMPool</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ImageCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ImageWrapper</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ImageWriteQueue</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InputCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InteractiveToolsFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InteractiveVisualizers</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InterchangeCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">InterchangeEngine</span></div><div class="module-item"><span class="dot"></span><span class="name mono">IoStoreUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Json</span></div><div class="module-item"><span class="dot"></span><span class="name mono">JsonObjectGraph</span></div><div class="module-item"><span class="dot"></span><span class="name mono">JsonUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Landscape</span></div><div class="module-item"><span class="dot"></span><span class="name mono">LauncherPlatform</span></div><div class="module-item"><span class="dot"></span><span class="name mono">LauncherServices</span></div><div class="module-item"><span class="dot"></span><span class="name mono">LevelSequence</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Localization</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MaterialBaking</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MaterialShaderQualitySettings</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MaterialUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MeshDescription</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MeshUtilitiesCommon</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MessageLog</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ModelessTools</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieScene</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MovieSceneTracks</span></div><div class="module-item"><span class="dot"></span><span class="name mono">NavigationSystem</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Navmesh</span></div><div class="module-item"><span class="dot"></span><span class="name mono">NetworkFileSystem</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PakFile</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PakFileUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PhysicsUtilities</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Projects</span></div><div class="module-item"><span class="dot"></span><span class="name mono">PropertyEditor</span></div><div class="module-item"><span class="dot"></span><span class="name mono">RHI</span></div><div class="module-item"><span class="dot"></span><span class="name mono">RawMesh</span></div><div class="module-item"><span class="dot"></span><span class="name mono">RenderCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Renderer</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SandboxFile</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ScriptDisassembler</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SkeletalMeshDescription</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SkeletalMeshUtilitiesCommon</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Slate</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SlateCore</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Sockets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SourceControl</span></div><div class="module-item"><span class="dot"></span><span class="name mono">StaticMeshDescription</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SubobjectDataInterface</span></div><div class="module-item"><span class="dot"></span><span class="name mono">SwarmInterface</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TargetDeviceServices</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TargetPlatform</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TextureUtilitiesCommon</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TimeManagement</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ToolMenus</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ToolWidgets</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TraceAnalysis</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TraceLog</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TraceServices</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TypedElementFramework</span></div><div class="module-item"><span class="dot"></span><span class="name mono">TypedElementRuntime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">UMG</span></div><div class="module-item"><span class="dot"></span><span class="name mono">UncontrolledChangelists</span></div><div class="module-item"><span class="dot"></span><span class="name mono">UnrealEdMessages</span></div><div class="module-item"><span class="dot"></span><span class="name mono">ViewportPanelStyle</span></div><div class="module-item"><span class="dot"></span><span class="name mono">WidgetRegistration</span></div><div class="module-item"><span class="dot"></span><span class="name mono">WindowsPlatformFeatures</span></div><div class="module-item"><span class="dot"></span><span class="name mono">Zen</span></div>
    </div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Build rule file</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        <span class="mono">Editor/UnrealEd/UnrealEd.Build.cs</span>
      </div>
    </div>
  </aside>
</div>
