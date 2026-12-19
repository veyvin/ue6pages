---
layout: default
title: A2UI编辑器 / A2UI Editor
---



<!-- Hero card -->
<div class="hero">
  <div class="hero-top">
    <div class="hero-badge">A</div>
    <div class="hero-info">
      <div class="hero-subtitle">Plugin / 插件</div>
      <div class="hero-title">A2UI Editor</div>
      <div class="hero-title-cn">A2UI编辑器 · 在编辑器中本地绘制 A2UI 表面：表面提供程序构建的数据模型上</div>
      <div class="hero-tags"><span class="chip chip-primary"><span style="width:6px;height:6px;border-radius:50%;background:var(--primary);display:inline-block;"></span>Editor</span><span class="chip">Epic Games, Inc.</span></div>
    </div>
  </div>
  <div class="meta-grid"><div class="meta-item"><div class="meta-label">Version</div><div class="meta-value mono">1.0</div></div><div class="meta-item"><div class="meta-label">Engine</div><div class="meta-value mono">—</div></div><div class="meta-item"><div class="meta-label">Author</div><div class="meta-value">Epic Games, Inc.</div></div><div class="meta-item"><div class="meta-label">Modules</div><div class="meta-value mono">5</div></div><div class="meta-item file-col"><div class="meta-label">Plugin File</div><div class="file-path mono">Plugins/Experimental/A2UI/A2UIEditor/A2UIEditor.uplugin</div></div></div>
</div>

<!-- Two-column content -->
<div class="content-grid">
  <div>
    <div class="card">
      <div class="card-title"><span class="card-title-sep"></span>Description<span class="card-title-cn">描述</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active">在编辑器中本地绘制 A2UI 表面：表面提供程序构建的数据模型上的 JSON 布局，具有本地和 Python 操作以及每个表面的可停靠窗口； A2UIEditorMCP 插件通过 MCP 向代理和 Web 客户端提供界面。启用 PythonScriptPlugin 时使用 Python。 A2UIVerse 通过 Verse 代码模型将布局绑定到 Verse 类：值和形状行作为数据，由常用操作编辑，无需脚本。 A2UIVerseDebuggerPanel 显示 Verse 代码模型调试器的类视图中的类布局。 Surface 来自在其编辑器 ini 中的 [A2UIEditor] Surfaces 下列出 Surface.json 文件夹的插件。</div><div class="lang-content">Draws A2UI surfaces natively in the editor: a JSON layout over a data model that a surface provider builds, with native and Python actions and a dockable window per surface; the A2UIEditorMCP plugin serves the surfaces to agents and web clients over MCP. Python is used when the PythonScriptPlugin is enabled. A2UIVerse binds layouts to Verse classes through the Verse Code Model: values and shape rows as data, edited by stock actions with no script. A2UIVerseDebuggerPanel shows the layout of a class in the Verse Code Model Debugger's class view. Surfaces come from plugins that list a Surface.json folder under [A2UIEditor] Surfaces in their Editor ini.</div></div></div>
    </div>
    <div class="card usage-card" id="usage" data-usage-source="pending">
      <style>.usage-steps{margin:0;padding-left:22px}.usage-steps li{margin-bottom:12px;line-height:1.7}.usage-steps li:last-child{margin-bottom:0}.usage-code{font-family:'JetBrains Mono',ui-monospace,monospace;font-size:12.5px;background:var(--surface-container-highest);padding:1px 7px;border-radius:8px;word-break:break-all}.usage-note{margin-top:16px;font-size:13px;color:var(--on-surface-variant);line-height:1.6}.usage-card .desc-body .bilingual-block{margin-bottom:0}</style>
      <div class="card-title"><span class="card-title-sep"></span>How to use<span class="card-title-cn">使用方法</span></div>
      <div class="desc-body"><div class="bilingual-block"><div class="lang-tabs"><button class="lang-tab active" onclick="switchLang(this)">中文</button><button class="lang-tab" onclick="switchLang(this)">English</button></div><div class="lang-content active"><ol class="usage-steps"><li><code class="usage-code">A2UI Editor</code> 的使用方法还没按这一份插件单独写完。这里故意不再套「编辑 > 插件启用 / 在 Build.cs 加依赖」的通用模板。</li></ol><p class="usage-note">正在逐条用 AI 按该条目的真实工作流补全。</p></div><div class="lang-content"><ol class="usage-steps"><li>Per-item how-to for <code class="usage-code">A2UI Editor</code> is not written yet. A generic enable-plugin / Build.cs template is intentionally omitted.</li></ol><p class="usage-note">Being filled one item at a time from that item’s real workflow.</p></div></div></div>
    </div>

    
  </div>
  <aside class="detail-sidebar">
    <div class="sidebar-card"><div class="sidebar-card-title">Modules (5)</div><div class="module-item"><span class="dot"></span><span class="name mono">A2UITestSupport</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">A2UISlate</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">A2UIEditor</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">A2UIVerse</span><span class="tag runtime">Runtime</span></div><div class="module-item"><span class="dot"></span><span class="name mono">A2UIVerseDebuggerPanel</span><span class="tag runtime">Runtime</span></div></div>
    <div class="sidebar-card" style="background:var(--surface-container);">
      <div class="sidebar-card-title">Auto-generated</div>
      <div style="font-size:12px;color:var(--on-surface-variant);line-height:1.6;">
        Sourced from <span class="mono">Plugins/Experimental/A2UI/A2UIEditor/A2UIEditor.uplugin</span>. Updated daily from the Unreal Engine source tree.
      </div>
    </div>
  </aside>
</div>
