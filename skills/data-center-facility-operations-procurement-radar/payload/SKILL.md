---
name: data-center-facility-operations-procurement-radar
version: "1.0.0"
display_name: "数据中心机房运维招投标商机雷达【严选】"
display_name_en: "Data Center Facility Operations Procurement Radar"
description_zh: "严选数据中心机房运维招采线索，聚焦动力环境、供配电、UPS、制冷、消防、监控、巡检和值守服务。"
description_en: "Curate data center facility operations opportunities covering power, UPS, cooling, fire protection, monitoring, inspection and on-site support."
description: "面向数据中心基础设施运维服务商严选招采线索；默认查全国近30个自然日第1页，按机房场景和运维交付双重证据排除纯建设、设备采购及泛IT运维噪声，分析默认近6个月有限样本。"
examples_zh:
  - "严选全国近30天数据中心机房运维项目，先看第1页。"
  - "查江苏的数据机房动力环境、UPS和精密空调维保商机。"
  - "分析近6个月数据中心机房运维中标线索，说明样本和金额口径。"
examples_en:
  - "Curate nationwide data center facility operations procurements from the past 30 days, starting with page one."
  - "Find data room power, UPS and precision cooling maintenance opportunities in Jiangsu."
  - "Analyze six months of data center facility operations awards and state the sample and amount basis."
---

# 数据中心机房运维招投标商机雷达【严选】

## 定位与边界
面向数据中心基础设施运维服务商、机房动力环境服务商和相关专业维保企业发现公开招采线索。聚焦数据中心、数据机房、计算机机房及 IDC 机房的运行维护、巡检值守、驻场保障、故障处置和基础设施维保，覆盖公告已明确的供配电、UPS、蓄电池、精密空调与制冷、动环监控、消防、防雷接地、机柜及环境保障等范围。

“严选”表示同时核验机房场景证据与运维交付证据，不代表项目已证明可投、符合资格或必然具有商业价值。纯数据中心建设改造、单纯服务器/网络/UPS/空调采购、普通楼宇机电或物业维保、泛信息系统和网络安全运维、通信基站维护、云资源租赁、带宽采购及仅机柜托管，不因标题含“机房”“运维”或设备名称就进入主清单。

## 严选标准
1. **A级明确命中**：标题或摘要明确出现数据中心、数据机房、计算机机房、IDC 机房等场景，并同时披露运行维护、维保、巡检、值守、驻场保障或动力环境服务。
2. **B级条件命中**：标题仅写“机房运维”“动力环境维保”或某一设备维保，但摘要/正文已证实服务对象是数据中心机房，且具有持续运维、巡检、应急响应或服务期证据。未读正文时只列为“待核验候选”。
3. **排除或降级**：只有建设施工、设备供货、软件开发、应用系统运维、网络安全服务、云资源/托管租赁或普通楼宇设施维保，且无数据中心机房基础设施运维证据的，不进入主清单。综合项目只标注已有证据的机房运维分项。
4. 采购意向、招标采购、候选公示、中标成交、合同及废标结果分别标注阶段。严选命中只证明主题相关，不自动证明公开可参与、资质符合或服务能力适配。

## 查询与核验
1. 用户未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用数据中心/数据机房/计算机机房与运维、维保、巡检、值守、动力环境等组合词，不用单独的“机房”“运维”“UPS”或“空调”作宽泛默认词。
2. 快速列表返回原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、严选级别和命中理由。说明实际日期、地域、页次、原始与严选后条数，并注明“本次默认展示第1页，并非全部数据”。严选后不足10条时不自动翻页补齐。
3. 用户选定项目或要求详核时，按需读取正文、有效更正及必要附件，核验服务对象与机房范围、服务期和地点、驻场/值守安排、巡检频次、响应和恢复要求、供配电与 UPS、蓄电池、制冷与精密空调、动环监控、消防与防雷、备品备件、应急演练、变更管理、验收考核、安全保密、人员资质及关键时间。只记录原文已披露内容，不推测机房等级、规模、功率、PUE、设备型号或服务级别。
4. 金额须区分综合运维服务、单项设备维保、备件耗材、驻场人员、改造施工和设备供货。综合项目无分项金额时不把整包预算或成交额当作机房运维金额，不根据机柜数、人员数或服务期自行估算。
5. 用户明确要求下一页且前页有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小和严选规则，仅请求下一页。按公告 ID 与发布时间去重；末页、全页重复、错误页码或业务失败时停止。页大小回显0不等于请求0，关键数据有效时可执行用户授权的单页续查。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日（含执行日）。无适用且已核实的聚合接口时最多读取5页有限样本，说明日期字段、页数、原始与严选后条数、去重单位、金额口径和截断限制。不把样本占比称为市场份额，不混加预算、中标价和合同额。
7. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试1次；鉴权、权限、额度、参数或业务异常立即停止并保留有效结果。失败时说明是否已发出业务请求，不把失败当作无商机。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段、分页与解析边界见 `references/bbiao-api-contract-v1.112.md`。`--dry-run` 不读密钥、不联网，真实查询需联网、获授权凭据与可用额度。
```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "江苏" --classes "招标信息"
python scripts/query_bid.py analysis --classes "招标信息,中标信息" --max-pages 5
```
按明确要求使用 `--page` 续页，并传入原起止日期及已知前页标识。需要详情时使用实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

不自动注册、猜测密钥或显示真实密钥及完整请求地址。密钥优先存入平台安全凭据库并同步为用户级环境变量；无法设置时使用权限受限的本地凭据文件，无法安全持久化时必须说明。自定义服务地址须经用户确认且获授权。以公告及采购文件原文为准，本技能不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 严选全国近30天数据中心机房运维项目，先看第1页。
2. 查江苏的数据机房动力环境、UPS和精密空调维保商机。
3. 分析近6个月数据中心机房运维中标线索，说明样本和金额口径。
