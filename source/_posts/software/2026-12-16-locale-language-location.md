---
layout: post
title:  Vibe Coding 中的国际化：分清 location、language 与 locale
date:   2026-12-16 10:00:00 +0800
categories: software
tag: [software]
---

让 AI 生成一个“支持多语言”的应用并不难，难的是它生成的数据模型是否正确。最常见的问题是：AI 用一个 `locale` 字段同时表示用户在哪里、用户读什么语言、日期和货币按什么格式显示，结果在“人在中国、界面用英文、金额按人民币结算”这类真实场景里出错。

本文先说明 `location`、`language`、`locale` 三个概念的区别，再给出 Vibe Coding 时可以直接写进提示词或项目规则的最佳实践。

<!-- more -->

## 1. 三个概念分别回答什么问题

| 概念 | 含义 | 回答的问题 | 典型取值 |
| --- | --- | --- | --- |
| `location` | 地理位置 | 用户（设备）在哪里？ | `CN`、经纬度 |
| `language` | 语言偏好 | 用户读什么语言？ | `zh-Hans`、`en` |
| `locale` | 区域语言环境 | 内容按哪个地区的习惯格式化？ | `zh-CN`、`en-US` |

一个例子：用户身处中国大陆，手机界面是英文，日期和数字希望按美国习惯显示。

```text
location = CN
language = en
locale   = en-US
```

三个值彼此独立，不能互相推导。

### 1.1 location：地理位置

描述用户或设备当前所在的地理区域，通常用 ISO 3166-1 国家/地区代码（`CN`、`US`、`HK`、`JP`）或经纬度表示。

适用场景：

- 天气、地图、附近的服务；
- 当地法律法规与服务可用性判断；
- 区域性内容（如本地活动、本地价格）。

需要注意：location 不等于用户的国籍或常住地，IP 归属地也只是 location 的一种近似来源，在使用代理或漫游时并不可靠。

### 1.2 language：语言偏好

描述用户希望阅读的自然语言，用于 UI 文案翻译、错误提示、内容语言选择和多语言资源加载。

```text
zh       // 中文
zh-Hans  // 简体中文
zh-Hant  // 繁体中文
en       // 英语
ja       // 日语
```

language 只决定“用什么语言写”，不决定日期、数字和货币格式。

### 1.3 locale：区域语言环境

locale 通常由“语言 + 地区”组成，决定一组文化习惯与数据格式：

- 日期与时间格式；
- 数字格式（小数点、千位分隔符）；
- 货币的显示格式；
- 排序规则（collation）；
- 复数规则、大小写转换规则。

同一个日期在不同 locale 下的显示（Node.js 24 实测，不同运行时的 ICU 数据版本可能导致细微差异）：

| locale | 语言 | 地区 | `2026-12-16` 的默认显示 |
| --- | --- | --- | --- |
| `zh-CN` | 中文 | 中国大陆 | 2026/12/16 |
| `zh-TW` | 中文 | 台湾地区 | 2026/12/16 |
| `zh-HK` | 中文 | 香港地区 | 16/12/2026 |
| `en-US` | 英语 | 美国 | 12/16/2026 |
| `en-GB` | 英语 | 英国 | 16/12/2026 |
| `ja-JP` | 日语 | 日本 | 2026/12/16 |

数字格式同样随 locale 变化：

```javascript
const n = 1234567.89;

new Intl.NumberFormat('en-US').format(n); // 1,234,567.89
new Intl.NumberFormat('de-DE').format(n); // 1.234.567,89
```

### 1.4 容易被混进 locale 的另外两个字段

- `timezone`：时区，使用 IANA 时区标识，如 `Asia/Shanghai`、`America/New_York`。
- `currency`：货币，使用 ISO 4217 代码，如 `CNY`、`USD`、`HKD`。

`en-US` 只说明“按美国习惯格式化”，并不说明用户在美国时区，也不说明用户用美元结算：

```javascript
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'CNY' }).format(1234.5);
// CN¥1,234.50
```

货币由业务决定，locale 只负责“怎么显示”。

## 2. 为什么 AI 生成的代码经常在这里出错

AI 在训练数据中见过大量“简化版”的国际化代码，因此在没有明确约束时，常见以下几种生成结果：

1. **一个字段管全部**：只有 `locale`，再用它推导货币和时区，例如 `locale === 'zh-CN' ? 'CNY' : 'USD'`。
2. **用 IP 决定语言**：根据 IP 归属地切换界面语言，海外华人或出差用户看到的是看不懂的语言。
3. **手写格式化**：用字符串拼接日期（`${y}-${m}-${d}`）或用 `toFixed(2)` 加逗号处理金额，而不是使用 `Intl` API。
4. **标签格式不统一**：同一个项目里同时出现 `zh_CN`、`zh-cn`、`zh-CN`、`cn`。
5. **存储本地时间**：数据库里存的是格式化后的字符串或不带时区的本地时间。
6. **语言写死在 locale 里**：把 `zh-TW` 直接等同于“繁体中文”，忽略了新加坡用户使用 `zh-SG`（简体）、香港用户的 `zh-HK` 等情况。

这些问题在单一市场的 Demo 里不会暴露，一旦有跨地区用户就会集中出现，而且修改时往往涉及数据库字段和 API 契约，成本很高。所以最好在项目开始时就把规则交给 AI。

## 3. 最佳实践

### 3.1 用户偏好模型：五个字段独立维护

```typescript
interface UserPreferences {
  location?: string;  // ISO 3166-1 alpha-2，如 'CN'
  language?: string;  // BCP 47 语言标签，如 'zh-Hans'
  locale?: string;    // BCP 47 locale，如 'zh-CN'
  timezone?: string;  // IANA 时区，如 'Asia/Shanghai'
  currency?: string;  // ISO 4217，如 'CNY'
}
```

每个字段只承担一个职责：

| 字段 | 职责 | 不应该用来做什么 |
| --- | --- | --- |
| `location` | 地理相关业务 | 决定界面语言 |
| `language` | 选择翻译资源 | 决定数字、日期格式 |
| `locale` | 格式化日期、数字、排序 | 决定货币、时区 |
| `timezone` | 时间的展示与计算 | 从 locale 推导 |
| `currency` | 金额的计价单位 | 从 locale 或 location 推导 |

### 3.2 取值来源与优先级

每个字段都应当有明确的来源优先级，用户的显式设置永远最高：

```mermaid
flowchart LR
    A[用户显式设置] --> B[账号中保存的偏好]
    B --> C[系统/浏览器设置]
    C --> D[应用默认值]
```

各字段的推荐默认来源：

- `language` / `locale`：浏览器的 `navigator.languages`、HTTP `Accept-Language` 请求头、操作系统设置。
- `timezone`：`Intl.DateTimeFormat().resolvedOptions().timeZone`。
- `location`：定位授权结果，其次是 IP 归属地；只用于地理业务。
- `currency`：由业务规则决定（如账户开户地区、商品售卖地区），不从 locale 推导。

### 3.3 统一使用 BCP 47 标签并规范化

- 使用连字符 `zh-CN`，不使用下划线 `zh_CN`（后者是 POSIX/Java 的旧格式，需要在系统边界做转换）。
- 入库和传输前统一规范化：

```javascript
Intl.getCanonicalLocales(['EN-us', 'zh-hant-tw']);
// ['en-US', 'zh-Hant-TW']

Intl.getCanonicalLocales('zh_CN');
// RangeError：不是合法的 BCP 47 标签
```

- 中文场景优先用文字（script）子标签区分简繁：`zh-Hans`、`zh-Hant`。需要从 locale 推断文字时，用 `Intl.Locale` 的 `maximize()`，不要自己写映射表：

```javascript
new Intl.Locale('zh-TW').maximize().toString(); // 'zh-Hant-TW'
new Intl.Locale('zh-CN').maximize().toString(); // 'zh-Hans-CN'
```

### 3.4 格式化一律交给 Intl，不手写

| 需求 | 使用的 API |
| --- | --- |
| 日期时间 | `Intl.DateTimeFormat` |
| 数字、货币、百分比 | `Intl.NumberFormat` |
| 相对时间（“昨天”“3 分钟前”） | `Intl.RelativeTimeFormat` |
| 复数（1 item / 2 items） | `Intl.PluralRules` |
| 排序 | `Intl.Collator` |

排序是一个容易被忽视的例子：

```javascript
const names = ['张三', '李四', '王五', '阿明'];

names.sort();
// ['张三', '李四', '王五', '阿明']（按 UTF-16 编码排序）

names.sort(new Intl.Collator('zh-CN').compare);
// ['阿明', '李四', '王五', '张三']（按拼音排序）
```

### 3.5 时间：存储用 UTC，展示时再转换

- 数据库存 UTC 时间戳或 ISO 8601 字符串（带 `Z` 或时区偏移）。
- 展示时同时传入 `locale` 和 `timezone`：

```javascript
const t = new Date('2026-12-16T08:30:00Z');

new Intl.DateTimeFormat('zh-CN', {
  timeZone: 'Asia/Shanghai', dateStyle: 'long', timeStyle: 'short',
}).format(t);
// 2026年12月16日 16:30

new Intl.DateTimeFormat('en-US', {
  timeZone: 'Asia/Shanghai', dateStyle: 'long', timeStyle: 'short',
}).format(t);
// December 16, 2026 at 4:30 PM
```

同一时刻、同一时区，只有格式随 locale 变化，这正是字段分离的价值。

### 3.6 API 契约中显式传递

- 请求方通过 `Accept-Language` 传递语言偏好，服务端在响应中通过 `Content-Language` 告知实际使用的语言。
- 需要时区或货币的接口，用独立参数（如 `timezone`、`currency`）传递，不要让服务端从语言推测。
- 服务端返回原始数据（UTC 时间、数值金额 + 货币代码），格式化尽量放在展示层完成。

## 4. 如何把规则交给 AI

Vibe Coding 的关键是把约束写成 AI 能稳定遵守的规则，而不是在每次生成后人工纠错。

### 4.1 写进项目规则文件

把下面这段放进 `AGENTS.md`、`CLAUDE.md`、`.cursorrules` 等项目级规则文件，AI 每次生成代码时都会读取：

```markdown
## 国际化规则

- 用户偏好拆成五个独立字段：location（ISO 3166-1）、language（BCP 47）、
  locale（BCP 47）、timezone（IANA）、currency（ISO 4217）。
- 禁止从 locale 推导 currency 或 timezone；禁止用 IP 归属地决定界面语言。
- 语言标签统一使用 BCP 47 连字符格式（zh-CN），入库前用 Intl.getCanonicalLocales 规范化。
- 日期、数字、货币、相对时间、复数、排序一律使用 Intl API，禁止手写格式化。
- 时间以 UTC 存储，展示时传入 locale 与 timezone。
- 金额以「数值 + 货币代码」存储与传输，格式化在展示层完成。
- 取值优先级：用户显式设置 > 账号偏好 > 系统/浏览器设置 > 应用默认值。
```

### 4.2 在单次需求中写清楚场景

与其说“帮我加上多语言支持”，不如把边界条件写出来：

```text
为设置页增加语言、地区格式、时区、货币四个独立选项。
要求：
1. 四者互不推导，默认值分别来自 navigator.languages、navigator.languages、
   Intl 解析出的时区、业务配置的默认货币。
2. 订单列表的时间和金额使用 Intl 格式化。
3. 补充测试用例：用户 language=en、locale=en-US、timezone=Asia/Shanghai、
   currency=CNY 时，订单时间和金额的显示结果。
```

最后一条很重要：给 AI 一个“非典型组合”的测试用例，能有效检验它是否真的把字段分开了。

### 4.3 生成后的检查清单

审阅 AI 生成的代码时，重点搜索以下内容：

- [ ] 是否存在 `locale === 'zh-CN' ? ... : ...` 之类从 locale 推导业务值的分支；
- [ ] 是否出现 `zh_CN`、`cn`、`chinese` 等非 BCP 47 标签；
- [ ] 是否有手写的日期拼接、`toFixed` 加逗号的金额处理；
- [ ] 数据库中的时间字段是否带时区信息；
- [ ] 金额字段是否同时存储了货币代码；
- [ ] 语言切换逻辑是否依赖 IP 归属地；
- [ ] 测试用例是否覆盖了“语言、地区、时区、货币不一致”的组合。

## 5. 小结

- `location` 回答“在哪里”，`language` 回答“读什么语言”，`locale` 回答“按什么习惯格式化”。
- `timezone` 和 `currency` 是另外两个独立维度，不要隐含在 `locale` 中。
- 五个字段独立维护、各自有明确来源，用户显式设置优先。
- 格式化交给 `Intl`，时间存 UTC，金额存“数值 + 货币代码”。
- 在 Vibe Coding 中，把这些规则写进项目规则文件，并用非典型组合的测试用例验证 AI 的输出。
