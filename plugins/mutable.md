---
layout: default
title: 可变的 / Mutable
---

<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge">M</div>
    <div class="hero-info">
      <div class="hero-subtitle">Plugin / 插件</div>
      <div class="hero-title">Mutable</div>
      <div class="hero-title-cn">可变的 · Mutable 添加了工具和运行时来为您的游戏创建可定制的对象。</div>
      <div class="hero-tags"><span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Mutable</span><span class="chip">Epic Games, Inc.</span></div>
    </div>
  </div>
  <div class="meta-grid"><div class="meta-item"><div class="meta-label">Version</div><div class="meta-value mono">1.8.0</div></div><div class="meta-item"><div class="meta-label">Engine</div><div class="meta-value mono">—</div></div><div class="meta-item"><div class="meta-label">Author</div><div class="meta-value">Epic Games, Inc.</div></div><div class="meta-item"><div class="meta-label">Modules</div><div class="meta-value mono">5</div></div><div class="meta-item file-col"><div class="meta-label">Plugin File</div><div class="file-path mono">Plugins/Mutable/Mutable.uplugin</div></div></div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Description<span class="card-title-cn">描述</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">Mutable 添加了工具和运行时来为您的游戏创建可定制的对象。</div><div class="lang-content">Mutable adds the tools and runtime to create customizable objects for your games.</div></div></div>
    </div>
    
    

    

    

    

    

        <div class="card role-card" id="role">
      <div class="card-title"><span class="card-title-sep"></span>Role<span class="card-title-cn">作用</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><p>Epic 在插件/模块描述里写的职责是：Mutable 添加了工具和运行时来为您的游戏创建可定制的对象。</p><p>这是引擎 Plugins 目录下的官方插件，由对应 .uplugin 描述其职责。</p><p>它打包的模块包括：MutableRuntime, CustomizableObject, MutableTools, MutableValidation, CustomizableObjectEditor。运行时逻辑在非 Editor 模块里，编辑器 UI 在 *Editor 模块里。</p><p class="usage-note">作用说明综合了 Epic 在 .uplugin / Build.cs 中的官方描述，以及该插件在引擎源码树中的位置与模块职责（非「点启用」模板）。</p></div><div class="lang-content"><p>Epic’s own description of its job: Mutable adds the tools and runtime to create customizable objects for your games.</p><p>This is an engine plugin under Plugins/; its .uplugin states its job.</p><p>It ships these modules: MutableRuntime, CustomizableObject, MutableTools, MutableValidation, CustomizableObjectEditor. Runtime lives in non-Editor modules; UI in *Editor modules.</p><p class="usage-note">Role text combines Epic’s official Description with where this item lives in the engine tree and which modules it ships — not an enable-plugin template.</p></div></div></div>
    </div>

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    <div class="card usage-card" id="usage" data-usage-source="ai">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li>启用 <code class="usage-code">Mutable</code>（运行时 <code class="usage-code">MutableRuntime</code>、<code class="usage-code">CustomizableObject</code>，工具 <code class="usage-code">MutableTools</code>、<code class="usage-code">MutableValidation</code>，编辑器 <code class="usage-code">CustomizableObjectEditor</code>）。</li><li>它提供工具与运行时来创建可定制对象（程序化生成角色/服饰/物件变体）。</li><li>在 Customizable Object 编辑器里搭建参数化资产，运行时按参数生成实例。</li><li>Game 模块依赖运行时模块；<code class="usage-code">CustomizableObjectEditor</code> 等只进 Editor Target。</li></ol><p class="usage-note">创建可定制对象的工具与运行时（程序化变体）。</p></div><div class="lang-content"><ol class="usage-steps"><li>Enable <code class="usage-code">Mutable</code> (runtime <code class="usage-code">MutableRuntime</code>, <code class="usage-code">CustomizableObject</code>, tools <code class="usage-code">MutableTools</code>, <code class="usage-code">MutableValidation</code>, editor <code class="usage-code">CustomizableObjectEditor</code>).</li><li>It provides tools and runtime to create customizable objects (procedural variants of characters/garments/props).</li><li>Build parametric assets in the Customizable Object editor and generate instances by parameters at runtime.</li><li>Game modules depend on runtime modules; <code class="usage-code">CustomizableObjectEditor</code> etc. go to Editor targets only.</li></ol><p class="usage-note">Tools and runtime for customizable objects (procedural variants).</p></div></div></div>
    </div>

  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card"><div class="sidebar-card-title">Modules (5)</div><div class="module-item"><span class="dot"></span><span class="name mono">MutableRuntime</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CustomizableObject</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MutableTools</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">MutableValidation</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">CustomizableObjectEditor</span><span class="tag runtime">Runtime</span></div></div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Auto-generated</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        Sourced from <span class="mono">Plugins/Mutable/Mutable.uplugin</span>. Updated daily from the Unreal Engine source tree.
      </div>
    </div>
  </aside>
</div>
