# 报告和机器清单

`begin` 生成 `manifest.json`，保留其 `report_id`、`window` 和 `base_checkpoint_sha256`。正文使用以下顺序，三级标题按内容命名，每个条目放一个唯一 HTML 标记。标题服务于阅读；除三个板块外无需机械增加标签。

```markdown
# 具身研究简报 · 日期 · 第 N 期

覆盖区间、检索区间、时区和证据边界。开头给出本期最有价值的判断。

## 具身学术研究

<!-- item:short-slug -->
### 工作名与关键变化

问题、方法机制与必要背景。

入选依据。交代对照对象、实质增量、可比条件和证据边界，引用对应的原始资料。

实际用途与仍待验证的问题。

## 开源项目与数据集

本期未发现达到收录标准的新增内容。

## AI 行业重要动态

同样按本期合格条目撰写。零收录时留一句说明。

## 后续跟踪

值得验证的问题及检索覆盖限制。
```

每项 `items` 的必填字段如下。`sources` 是已打开并读过的资料，不含仅在搜索结果看到的链接。`claims` 是简短转述和精确章节/表格定位，不存整篇原文。

正文用一两句解释入选依据。论文写明贡献类型，并把关键基线、数值与评测范围对应起来。数据集写明所补缺口及质量证据，框架写明相对现有方案的收益及所核查的可用性。用现有的 `sources[].claims` 定位支撑入选的证据。`change_summary` 继续记录相对历史报道的新事件。

```json
{
  "id": "short-slug",
  "work_id": "arxiv:2611.21607",
  "event_id": "v1",
  "section": "research",
  "title": "工作名称",
  "published_at": "2026-11-16",
  "date_source": "https://arxiv.org/abs/2611.21607",
  "change_summary": "相对历史的具体新增内容；首次报道写明首次发布了什么",
  "late_discovery": false,
  "late_reason": "",
  "sources": [
    {
      "url": "https://arxiv.org/abs/2611.21607",
      "accessed_at": "2026-11-19T13:00:00+08:00",
      "kind": "primary",
      "evidence_level": "full_text",
      "claims": [{"claim": "短句转述", "locator": "Section 3; Table 2"}]
    }
  ]
}
```

`published_at` 为带时区时间或 `YYYY-MM-DD`，以源文精度为准。`work_id` 用 `arxiv:<不带版本的ID>`、`github:<小写owner/repo>` 或 `org:<组织/产品>`，`event_id` 为版本或事件标识。来源 URL 自动去掉跟踪参数，arXiv 的不同链接形式合并；仍需要人工识别同一工作的跨站发布。

`sections` 必须包含 `research`、`open_source`、`industry`，各自填写 `status: complete` 和 `note`。这里的 complete 表示本期计划的检索已完成，不代表全网穷尽。任何关键检索仍失败则填写 `partial` 或 `failed`，只保留草稿，不提交覆盖时间。

`search_log` 每项填写 `section`、`query`、`searched_at`、`status`（`ok` 或 `failed`）、`urls`（实际检查的 URL）和 `note`。允许某次检索失败后以另一条成功记录补足，但不能把未执行的查询记为成功。

`excluded` 保存内部观察与不收录候选的 `title`、`url`、`reason`。观察项用“观察”开头，写明证据缺口及何时复审，例如“观察。缺同数据量强基线对照，作者补充该实验时复审。”其余用“不收录”开头，注明具体原因。两类候选都只留在证据清单，未进入已报道事件索引。提交前逐条对照原文复核取舍，校验脚本负责检查报告和状态的结构及一致性。
