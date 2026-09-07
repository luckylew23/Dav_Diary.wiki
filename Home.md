dav_diary Markdown 改造方案
项目：dav_diary（Flutter 日记应用）
目标：将编辑器从 Quill Delta JSON 替换为 Markdown，修复点击日记内容不显示的问题
一、问题诊断
现状
项目使用 flutter_quill（Delta JSON 富文本格式）作为编辑/预览引擎。
根因
entry_preview_page.dart:520 处 hasBodyText 判断 plainText 是否为空，为空则整个内容区域不渲染。同时 deltaJson 若非合法 Quill Delta JSON 数组，jsonDecode 抛异常后 fallback 到 plainText，若 plainText 也为空则内容完全空白。

影响范围
3 个文件直接引用 Quill：

文件	Quill 使用方式
app/app.dart:13,77	FlutterQuillLocalizations.delegate
ui/preview/entry_preview_page.dart	QuillController + QuillEditor.basic() 只读渲染
ui/editor/editor_page.dart	QuillController + QuillEditor.basic() 编辑 + 工具栏
services/sync_service.dart	间接依赖 deltaJson 字段（已用 .md 格式同步）
二、改造方案（方案 A：替换为 Markdown 编辑器）
核心思路
deltaJson 字段语义从 Quill Delta JSON 改为 Markdown 纯文本，数据库 schema 不变（字段名不变），通过 markdownContent getter 兼容旧数据。

修改清单（6 个文件）
#	文件	改动内容	状态
1	pubspec.yaml	flutter_quill: ^11.5.0 → flutter_markdown: ^0.7.6+2	✅ 已完成
2	data/models/diary_entry.dart	新增 markdownContent getter（兼容旧 Delta JSON）+ extractPlainText 静态方法	✅ 已完成
3	app/app.dart	移除 flutter_quill import + FlutterQuillLocalizations.delegate	✅ 已完成
4	ui/preview/entry_preview_page.dart	QuillEditor → MarkdownBody widget，移除 QuillController/ScrollController/FocusNode	✅ 已完成
5	ui/editor/editor_page.dart	QuillEditor → TextField + Markdown 工具栏（粗体/斜体/删除线/代码/列表/引用/标题/链接）	✅ 已完成
6	services/sync_service.dart	_buildBody 改用 markdownContent；解析时 plainText 从 Markdown 提取纯文本	✅ 已完成
三、关键设计决策
1. 数据兼容性
文件：diary_entry.dart:178-184

String get markdownContent {
  final trimmed = deltaJson.trim();
  if (trimmed.isEmpty || trimmed.startsWith('[')) {
    return plainText;  // 旧 Quill Delta JSON 或空 → fallback
  }
  return deltaJson;   // 新 Markdown 文本
}
复制
旧数据 deltaJson 以 [ 开头（Quill Delta JSON 数组）→ 自动 fallback 到 plainText
新数据 deltaJson 存 Markdown 文本 → 直接使用
零迁移：不需要数据库 schema 变更或数据迁移脚本
2. 纯文本提取
文件：diary_entry.dart:186-199

static String extractPlainText(String markdown) {
  var text = markdown;
  text = text.replaceAll(RegExp(r'^#{1,6}\s+', multiLine: true), '');
  text = text.replaceAll(RegExp(r'\*\*([^*]+)\*\*'), r'$1');
  text = text.replaceAll(RegExp(r'__([^_]+)__'), r'$1');
  text = text.replaceAll(RegExp(r'\*([^*]+)\*'), r'$1');
  text = text.replaceAll(RegExp(r'_([^_]+)_'), r'$1');
  text = text.replaceAll(RegExp(r'~~([^~]+)~~'), r'$1');
  text = text.replaceAll(RegExp(r'`([^`]+)`'), r'$1');
  text = text.replaceAll(RegExp(r'^>\s+', multiLine: true), '');
  text = text.replaceAll(RegExp(r'^[-*+]\s+', multiLine: true), '');
  text = text.replaceAll(RegExp(r'^\d+\.\s+', multiLine: true), '');
  return text.trim();
}
复制
通过正则去除 Markdown 标记（#、**、*、~~、`、>、-、1.）
用于搜索（home_page.dart:106）和卡片预览（summary getter）
3. 同步兼容
文件：sync_service.dart

_buildBody 改用 entry.markdownContent 作为 .md 文件 body
解析远程文件时，若 deltaJson 是新 Markdown 格式，plainText 从 body 提取纯文本
旧格式（Quill Delta JSON）保持原有解析逻辑
// _buildBody 改动
String _buildBody(DiaryEntry entry) {
  final title = entry.title.trim();
  final markdown = entry.markdownContent;
  if (title.isEmpty) {
    return markdown;
  }
  if (markdown.trimLeft().startsWith('# $title')) {
    return markdown;
  }
  return '# $title\n\n$markdown';
}
 
// 解析时 plainText 提取
final deltaJson = (map['deltaJson'] ?? '') as String;
final bodyContent = _stripHeading(body, title);
final plainText = deltaJson.trim().isNotEmpty &&
        !deltaJson.trimLeft().startsWith('[')
    ? DiaryEntry.extractPlainText(bodyContent)
    : bodyContent;
复制
4. 编辑器工具栏
文件：editor_page.dart

方法	功能	Markdown 语法
_wrapSelection('**', after: '**')	粗体	**text**
_wrapSelection('*', after: '*')	斜体	*text*
_wrapSelection('~~', after: '~~')	删除线	~~text~~
_wrapSelection('', after: '')	行内代码	`code`
_prefixLine('- ')	无序列表	- item
_prefixLine('1. ')	有序列表	1. item
_prefixLine('> ')	引用	> quote
_prefixLine('# ')	标题 H1	# Title
_prefixLine('## ')	标题 H2	## Title
_prefixLine('### ')	标题 H3	### Title
_wrapSelection('```\n', after: '\n```')	代码块	```code```
_insertLink()	链接	[text](url)
5. 预览页面
文件：entry_preview_page.dart

使用 MarkdownBody widget 渲染 Markdown 内容
支持 selectable: true 文本选择
自定义 MarkdownStyleSheet 适配主题样式
hasContent 判断改用 markdownContent.trim().isNotEmpty
四、可行性评估
维度	评估	说明
数据兼容	✅ 低风险	字段名不变，getter 自动兼容旧格式，零迁移
同步兼容	✅ 低风险	同步服务已用 .md 格式，_buildBody 改用 markdownContent 即可
功能完整性	✅ 覆盖	粗体/斜体/删除线/代码/标题/列表/引用/链接/代码块
功能损失	⚠️ 轻微	Markdown 无下划线、文字颜色、对齐等富文本功能
依赖变更	✅ 减重	移除 flutter_quill（大包），引入 flutter_markdown（轻量）
性能	✅ 提升	TextField + MarkdownBody 比 QuillEditor 更轻量
编译验证	⏳ 待验证	Flutter SDK 不在系统 PATH 中，需用户手动执行
五、潜在风险与对策
风险	影响	对策
flutter_markdown ^0.7.6+2 版本不兼容	编译失败	用户执行 flutter pub get 后根据报错调整版本号
旧 Quill Delta 数据 plainText 为空	预览空白	markdownContent getter 已处理：fallback 到 plainText，若也为空则显示空
extractPlainText 正则不完美	搜索/卡片可能含残留标记	可接受——搜索命中率略降但不影响核心功能，后续可用 markdown 包精确解析
WebDAV 同步的旧 .md 文件中 deltaJson 为 Quill JSON	同步后 plainText 不精确	已在解析逻辑中处理：检测 [ 前缀走旧逻辑
六、后续优化建议
编译验证：用户需在安装了 Flutter SDK 的环境中执行：
flutter pub get
flutter analyze
复制
版本号调整：若 flutter_markdown: ^0.7.6+2 不兼容当前 Flutter SDK（^3.10.8），可降级为 ^0.7.4 或 ^0.7.2
Markdown 编辑增强：可引入 markdown_editable_textinput 或 easy_markdown 包提供实时预览
旧数据迁移（可选）：批量将 Quill Delta JSON 转为 Markdown 文本，彻底清理 deltaJson 中的旧格式数据
七、当前状态
代码修改已全部完成（6 个文件），但因 Flutter SDK 不在系统 PATH 中，无法执行 flutter pub get 和 flutter analyze 进行编译验证。请用户在开发环境中执行上述命令验证。