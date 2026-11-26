# 按教学计划生成教案

这是一个 WorkBuddy/CodeBuddy 插件：用户上传教学计划并告诉它授课日期，即可按计划载明的课时数生成表格式中文 Word 教案。版式取自示例教案；顶部“部门、教师、上课时间、教研组长签字”均留空，可打印后填写。

## 安装

下载仓库根目录的 `workbuddy-lesson-plan-plugin.zip`，解压后按 [腾讯云插件系统文档](https://cloud.tencent.com/document/product/1831/137027) 加载解压得到的插件目录：

```text
codebuddy --plugin-dir ./workbuddy-lesson-plan
```

在 WorkBuddy/CodeBuddy 中调用 `/lesson-plan-from-schedule:write-lesson-plan 2026-11-25`，并上传教学计划。仓库根目录的 `workbuddy-lesson-plan-skill.zip` 是含根目录 `SKILL.md` 的独立技能包，适用于支持上传技能 ZIP 的 WorkBuddy 客户端。生成脚本依赖 Python 3.10+ 与 `python-docx`，首次使用安装 `requirements.txt`。

## 输出规则

- 日期用于从教学计划中定位任务，顶部日期栏保持空白。
- 从教学计划读取实际课时数，动态生成对应数量的课时段；每节活动合计40分钟，全课连续一套流程。教学过程依次为激趣导入、建立联结、明确任务、探究学习、练习反馈、综合应用、总结反馈、课堂小结；一课时各出现一次，多课时仅探究学习和练习反馈可重复。
- 多课时三维目标每维至少3条，一课时可按内容缩减；每项知识目标分别对应一个不同的探究小活动。
- 每次练习反馈包含针对难点的练习、诊断、反馈、订正、复测；每节至少两处思政融入。
- 仅设计意图中的思政文字红色加粗，目标/重难点短语加粗下划线；其他正文为常规字重。
- 保留板书、资源、评价、作业、反思占位。

如果计划中同一日期附近有多个任务且无法判断所属任务，插件会指出歧义，不擅自改写计划。

## 文件

- `assets/template.docx`：已清空个人信息和任务内容的教案表格模板。
- `skills/write-lesson-plan/SKILL.md`：WorkBuddy 执行指引。
- `schema/example.json` 及 `schema/example-1-period.json`、`schema/example-2-periods.json`：四、一、二课时结构化内容示例。
- `scripts/generate.py`：生成 Word 并应用指定样式。
- `scripts/validate.py`：检查课时、目标、思政数量和 Word 内容。

本插件本身不发送网络请求。上传的教学计划及生成结果只在使用者选择的工作目录处理。

## 本地构建和验证

```text
python scripts/generate.py schema/example.json output/sample.docx
python scripts/validate.py schema/example.json output/sample.docx
python scripts/package.py
```

此仓库依据腾讯云公开的插件目录规范制作。没有在 WorkBuddy 客户端完成端到端安装测试时，不应声称客户端兼容性已验证。
