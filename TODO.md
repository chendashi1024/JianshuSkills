# JianshuSkills 改造完成

## 简书编辑器 DOM 结构

```
页面URL: https://www.jianshu.com/writer

标题输入框: input._24i7u (type="text")
正文编辑器: textarea#arthur-editor._3swFR.source
图片上传按钮: a.fa-picture-o (点击后动态创建file input)
图片上传input: input#kalamu-upload-image[type="file"] (支持多图)
发布按钮: a 标签，文本内容为"发布文章"
```

## 已完成的改造任务

### 1. cdp_publish.py ✅
- [x] 文件头部文档字符串：掘金 → 简书
- [x] URL 常量替换
  - `JUEJIN_EDITOR_URL` → `JIANSHU_WRITER_URL = "https://www.jianshu.com/writer"`
  - `JUEJIN_HOME_URL` → `JIANSHU_HOME_URL = "https://www.jianshu.com"`
- [x] SELECTORS 替换为简书 DOM 选择器
- [x] 类名 `JuejinPublisher` → `JianshuPublisher`
- [x] `check_login()` 改为检测简书编辑器
- [x] `clear_cookies()` domain 改为 `.jianshu.com`
- [x] `open_login_page()` 改为简书登录页
- [x] `_fill_title()` 保持不变（简书也使用input）
- [x] `_fill_content()` 改为适配 textarea
- [x] `_upload_images()` 改为先点击图片按钮再上传
- [x] `_click_publish()` 简化为只点击"发布文章"链接
- [x] `publish()` 移除 category 和 tags 参数
- [x] CLI 描述文字改为简书

### 2. publish_pipeline.py ✅
- [x] 文档字符串：掘金 → 简书
- [x] import 类名 `JuejinPublisher` → `JianshuPublisher`

### 3. chrome_launcher.py ✅
- [x] Profile 目录名 `ZhihuProfiles` → `JianshuProfiles`

### 4. account_manager.py ✅
- [x] Profile 目录名 `ZhihuProfiles` → `JianshuProfiles`

### 5. README.md ✅
- [x] 全部重写为简书版本

### 6. SKILL.md ✅
- [x] 全部重写为简书文章发布助手

## 测试结果

✅ check-login: 成功检测登录状态
✅ fill: 成功填写标题和正文
✅ click-publish: 成功点击发布按钮
✅ publish_pipeline (preview): 完整流程测试通过

## 简书特点

1. **编辑器类型**: 简单的 textarea，不是 CodeMirror 或富文本编辑器
2. **图片上传**: 需要先点击图片按钮才会创建 file input
3. **发布流程**: 非常简单，只需点击"发布文章"链接即可
4. **无分类标签**: 简书不需要填写分类和标签

## 注意事项

- 简书的标题输入框选择器: `input._24i7u`
- 简书的正文编辑器选择器: `textarea#arthur-editor`
- 图片上传按钮选择器: `a.fa-picture-o`
- 发布按钮文本: "发布文章"
