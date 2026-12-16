# 投胎模拟器

Koishi 插件：随机投胎模拟，模拟降生中国与世界的各项人生结果，并查看记录与排行榜

[![GitHub](https://img.shields.io/badge/GitHub-araea%2Fkoishi--plugin--toutai-181717?logo=github&logoColor=white)](https://github.com/araea/koishi-plugin-toutai)
[![npm](https://img.shields.io/npm/v/koishi-plugin-toutai?logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/koishi-plugin-toutai)

## 安装

```sh
npm i koishi-plugin-toutai
```

启用插件，并安装 `database` 与 `puppeteer` 服务。

## 使用

发送 `toutai.投胎中国` 或 `toutai.投胎世界` 开始模拟。两次投胎之间有冷却时间，由 `nextReincarnationCooldownSeconds` 调整。

落点按出生人数抽取：世界投胎按各国年出生人数（人口 × 出生率）加权，中国投胎按各省分城乡、胎次、性别的出生人数加权，概率就是现实里新生儿的分布。

| 指令 | 说明 |
| --- | --- |
| `toutai` | 查看指令列表 |
| `toutai.投胎中国` | 开始中国模拟 |
| `toutai.投胎世界` | 开始世界模拟 |
| `toutai.中国投胎记录` / `toutai.世界投胎记录` | 查看记录 |
| `toutai.中国投胎排行榜` / `toutai.世界投胎排行榜` | 查看排行 |

## 配置

见[配置项](docs/config.md)。

## 限制 / 风险

需要 `database` 服务保存记录，以及 `puppeteer` 服务渲染投胎结果地图。

## 链接

- [MIT](LICENSE-MIT) / [Apache-2.0](LICENSE-APACHE)
