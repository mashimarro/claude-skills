# Claude Skills

Claude Code Skills 集合

## Skills 列表

### socratic-tutor（苏格拉底导师）

基于 YouTube 视频或合集的苏格拉底式学习导师。

**功能**：
- 发送 YouTube 链接 + 学习主题，自动提取字幕建立知识库
- 通过追问引导用户自己推导理解，永不直接给答案
- 所有知识点附带视频出处（链接 + 时间戳）
- 支持单个视频或播放列表合集

**触发方式**：
```
帮我学习 [主题]：[YouTube链接]
```

**依赖**：
- `youtube-transcript-api`（`pip install youtube-transcript-api`）
