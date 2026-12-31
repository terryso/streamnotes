---
title: "直播推流协议怎么选：RTMP、Enhanced RTMP、SRT 与 WHIP 对比"
seoTitle: "直播推流协议选型：RTMP、Enhanced RTMP、SRT 与 WHIP 对比"
description: "企业直播推流协议决定了音视频从现场编码器或浏览器上行到云端的稳定性、画质与延迟。本文系统对比 RTMP、Enhanced RTMP、SRT 与 WHIP（RFC 9725）的传输机制、编码支持、弱网表现与防火墙适配，给出按场景选型与上线联调清单。"
pubDate: 2026-12-31
draft: false
category: selection
tags: [推流协议, RTMP, Enhanced RTMP, SRT, WHIP, 企业直播]
tldr:
  - "推流（上行）与拉流（下行）是两段独立链路，更换推流协议不会自动改变观众端播放器，但会直接影响上行抗丢包、编码能力与端到端延迟。"
  - "固定有线网络与常规 H.264 场景首选 RTMP/RTMPS；需要用 H.265/AV1 省带宽且保留 TCP 兼容时，可评估 Enhanced RTMP。"
  - "跨境传输、户外弱网或多语种多音轨上行优先选 SRT（UDP + ARQ），需按链路 RTT 合理设置延迟缓冲，并提前确认 UDP 防火墙放行。"
  - "浏览器免安装开播或毫秒级互动上行适合 WHIP（RFC 9725），但需接受 WebRTC 弱网下优先保低延迟、主动降画质的策略。"
faq:
  - q: "把推流协议从 RTMP 换成 SRT 或 WHIP，观众端观看延迟就会立刻变低吗？"
    a: "不一定。端到端延迟由采集编码、推流上行、云端转码切片和观众端拉流协议共同决定。如果观众端仍使用传统 HLS 拉流，仅把推流换成 WHIP 只能省去上行阶段的几百毫秒到 1 秒左右，整体延迟仍主要受限于下行切片机制。"
  - q: "Enhanced RTMP 和传统 RTMP 有什么本质区别？"
    a: "Enhanced RTMP 在保持 RTMP/TCP 连接形态和端口兼容的前提下，通过标准化的 FourCC 扩展了 H.265（HEVC）、AV1、VP9 等现代视频编码以及多轨音视频和 HDR 元数据支持。但它底层仍是 TCP，在长距离高丢包网络下的队头阻塞问题并不会消失。"
  - q: "SRT 推流的延迟（latency）参数是不是设得越小越好？"
    a: "不是。SRT 通过 UDP 配合 ARQ 重传恢复丢包，latency 参数决定了接收端等待丢包重传的时间窗口。如果设得比链路往返时延（RTT）的数倍还小，重传包来不及到达就会直接丢弃，反而导致花屏或卡顿。工程上通常先测出到推流接入点的 RTT，再留出足够的重传余量。"
  - q: "企业内网防火墙限制严格时，哪种推流协议最容易跑通？"
    a: "通常是 RTMPS（基于 TCP 443 端口）。SRT 与 WHIP 默认依赖 UDP，若企业出口防火墙默认封禁出向 UDP 或对未知 UDP 限速，就需要提前申请端口白名单，或为 WHIP 配置基于 TCP/TLS 的 TURN 中继。"
sources:
  - title: "IETF RFC 9725: WebRTC-HTTP Ingestion Protocol (WHIP)"
    url: https://www.rfc-editor.org/rfc/rfc9725.html
  - title: "SRT (Secure Reliable Transport) 开源项目与协议文档"
    url: https://github.com/Haivision/srt
  - title: "Enhanced RTMP 规范（Veovera）"
    url: https://github.com/veovera/enhanced-rtmp
  - title: "OBS Studio：SRT 协议推流指南"
    url: https://obsproject.com/kb/srt-protocol-streaming-guide
related:
  - live-latency-protocols
  - obs-streaming-settings
  - live-weak-network-optimization
  - live-backup-failover
---

很多团队排查直播卡顿、画质发糊或海外上行断流时，第一反应是调低码率或更换 CDN，却忽略了链路最前端的“第一公里”——推流协议。推流协议负责把编码器、导播台或浏览器采集到的音视频送进云端接入点；第一公里不稳定，后面转码再清晰、分发节点再多，观众看到的依然是卡顿和花屏。

## 先分清推流协议与拉流协议

企业直播的媒体链路通常分为两段：从现场编码器到云端媒体服务叫**推流（Ingest / Contribution）**，从云端分发到观众播放器叫**拉流（Delivery / Playback）**。两者在云端接入层解耦，选型目标也完全不同：

- **推流端关注**：上行抗丢包能力、高画质编码支持、多音轨与加密传输、现场网络穿透能力。
- **拉流端关注**：海量并发分发成本、终端浏览器与 App 兼容性、首帧打开速度和播放延迟（关于拉流端延迟机制，可参考[直播延迟从哪里来：RTMP、HLS、LL-HLS、WebRTC 低延迟方案全解析](/articles/live-latency-protocols/)）。

因此，一套直播完全可以“SRT 推流 + HLS/FLV 拉流”，也可以“WHIP 推流 + WebRTC 拉流”。选推流协议时，不要把观众端的播放限制硬套到上行端。

## 四种主流推流协议的核心差异

目前企业直播与广电级活动里，最常进入备选清单的是传统 RTMP、Enhanced RTMP、SRT 和 WHIP。四者的核心差异体现在传输层、编码扩展和弱网策略上：

| 对比维度 | RTMP / RTMPS | Enhanced RTMP | SRT | WHIP（RFC 9725） |
|---|---|---|---|---|
| 传输层 | TCP（1935 / 443） | TCP（1935 / 443） | UDP + ARQ 重传 | WebRTC（SRTP/UDP，支持 TURN） |
| 封装与编码 | FLV，标准仅含 H.264 / AAC | 扩展 FLV，支持 H.265 / AV1 / VP9 及多轨 | MPEG-TS，编码无关，支持多音轨 | RTP，支持 H.264 / VP8 / VP9 / AV1 / Opus |
| 传输加密 | RTMPS 支持 TLS | 支持 TLS（RTMPS） | 原生 AES-128 / AES-256 | 原生 DTLS-SRTP |
| 弱网与高 RTT 表现 | TCP 队头阻塞，丢包易断流或积压延迟 | 与 RTMP 相同（受限于 TCP） | 可配重传窗口，抗丢包和跨境高 RTT 强 | 优先保低延迟，丢包时主动降码率/分辨率 |
| 防火墙友好度 | 高（RTMPS 走 TCP 443） | 高（同 RTMP/RTMPS） | 中（需放行 UDP 端口） | 中（依赖 ICE/STUN/TURN） |
| 典型接入端 | OBS、硬件编码器、各类推流 SDK | 新版 OBS、FFmpeg 与支持该规范的云接入 | 硬件编码器、OBS、广电级回传设备 | 浏览器原生、OBS 30+、WebRTC 推流端 |

具体到工程特性，四者各有边界：

- **RTMP / RTMPS** 是生态最成熟的“默认选项”。几乎所有推流软件、导播一体机和直播平台都原生支持，排查问题也最容易。但传统 RTMP 诞生较早，规范本身不包含 H.265 或 AV1，且底层 TCP 在丢包率上升或跨洲高 RTT 链路中容易触发拥塞退避与队头阻塞。
- **Enhanced RTMP** 由 Veovera 社区牵头推进，核心价值是在不推翻现有 RTMP 基础设施和 TCP 443 穿透能力的前提下，通过标准化 FourCC 补齐 H.265、AV1、VP9、HDR 以及多轨音视频能力。它解决的是“编码与封装老化”，而不是“TCP 弱网传输瓶颈”。
- **SRT（Secure Reliable Transport）** 专为不可靠公网上的高质量视频回传设计。它运行在 UDP 之上，通过可控延迟窗口内的 ARQ 选择性重传恢复丢包，并内置 AES 加密和基于 `streamid` 的路由鉴权。借助 MPEG-TS 封装，SRT 天然适合携带 H.265 高码率母流以及多路语言音轨。
- **WHIP（WebRTC-HTTP Ingestion Protocol）** 于 2025 年成为 IETF 正式标准（RFC 9725），用极简的 HTTP POST/DELETE 交互统一了 WebRTC 推流信令，替代了过去各家平台互不兼容的私有 WebRTC 推流接口。它的最大优势是**浏览器免安装直接开播**与**亚秒级上行延迟**，代价是 WebRTC 拥塞控制偏向“宁可模糊也要实时”，在网络抖动时画质波动会比 SRT 更明显。

## 按场景做选择：什么时候该换协议

如果不确定是否需要升级推流协议，可以直接对照以下四类常见企业场景做判断：

1. **固定演播室、会议室有线专线推流（常规 1080p H.264）**：继续使用 **RTMPS** 往往最稳妥。链路丢包极低、RTT 很短时，TCP 不会成为瓶颈，RTMPS 走 443 端口还能避免现场临时协调网络策略的风险。
2. **希望降低上行带宽或推 4K/HDR，但现场只能走 TCP 443**：优先评估 **Enhanced RTMP**（搭配 H.265 或 AV1）。前提是推流端编码器与云端接入点双方都已明确支持对应编码（编码选型可参考[企业直播与点播视频编码选型：H.264、H.265（HEVC）与 AV1 怎么取舍](/articles/video-codec-selection/)）。
3. **跨国连线、户外移动网络（4G/5G 聚合）或多语种同传回传**：优先选择 **SRT**。在存在持续丢包或 100ms 以上 RTT 的跨境链路上，SRT 能在固定延迟预算内把丢包补齐，避免画面停顿或 TCP 吞吐断崖下跌；同时 MPEG-TS 单流封装多路音轨的能力，也非常契合[企业直播多语言同传](/articles/live-simultaneous-interpretation/)与[直播弱网优化](/articles/live-weak-network-optimization/)场景。
4. **嘉宾远程通过浏览器直接推流、互动连麦或极低延迟活动**：选择 **WHIP**。嘉宾无需安装和配置 OBS，拿到浏览器链接与一次性鉴权 Token 即可开播；如果现场使用 OBS 等桌面端，也能通过 WHIP 直接接入支持 RFC 9725 的云端媒体服务。

## 切换协议前必须核对的 4 个工程条件

协议本身再先进，如果上下游没对齐，上线当天依然会翻车。切换前至少确认四件事：

### 1. 核对云端接入点与转码支持

不要只看平台宣传“支持 SRT 或 WHIP”，还要确认具体细节：SRT 支持哪种握手模式（通常是编码器做 Caller、云端做 Listener）、`streamid` 的鉴权格式是什么、是否支持 H.265 与多音轨直出；WHIP 则要确认鉴权方式（如 HTTP Bearer Token）、支持的音频编码（Opus）以及云端是否会自动转码成兼容全终端的 H.264/AAC 分发流。

### 2. 核对现场防火墙与 NAT 策略

企业办公网和酒店宴会厅网络经常只默认放行 TCP 80/443。使用 SRT 前，必须向现场 IT 确认目标接入点的 UDP 端口是否双向放行，以及出口路由器是否存在 UDP 限速或会话超时过短的问题。使用 WHIP 时，除 UDP 媒体端口外，还要确认是否提供 TCP/TLS 模式的 TURN 中继兜底。

### 3. 核对编码器参数与缓冲设置

不同协议对应的最佳编码器参数并不完全一致。例如，OBS 使用 SRT 推流时，`latency` 参数应基于实测到接入点的 RTT 来设置（通常留出数倍 RTT 的重传窗口，而不是盲目压到几十毫秒），码率也建议给重传开销预留足够的上行带宽余量。常规编码器关键帧、码率控制等基础配置可参考[OBS 推流参数怎么设](/articles/obs-streaming-settings/)。

### 4. 设计异构或双路容灾方案

重要活动不建议把所有希望押在单一协议上。很多团队会采用“主路 SRT + 备路 RTMPS”的组合：主路利用 SRT 获得更好的弱网抗丢包与画质稳定性，一旦现场临时切换网络或遇到 UDP 策略异常，备路 RTMPS 走 TCP 443 仍能快速顶上。主备切换与断流恢复的整体架构可参考[企业直播容灾怎么做](/articles/live-backup-failover/)。

## 上线前压测与联调清单

正式开播前 24～48 小时，建议在真实推流网络环境下按以下清单完成一次至少 30 分钟的持续推流测试：

- **链路摸底**：测量现场到目标推流接入点的平均 RTT、抖动与丢包率，并确认实测上行带宽至少为推流总码率的 1.5～2 倍。
- **端口验证**：使用最终协议和正式鉴权凭据推流，验证防火墙未阻断 UDP（SRT/WHIP）或非标端口。
- **参数核验**：检查云端收流后的分辨率、帧率、音画同步、关键帧间隔（GOP）以及多音轨映射是否与预期一致。
- **异常演练**：模拟拔网线 10 秒再恢复、切换备用网络，观察编码器自动重连速度与云端主备流无缝切换表现。
- **全链路回看**：不仅在导播台看推流状态绿灯，还要在手机 5G、企业 Wi-Fi 和桌面浏览器上实际拉流观看并录屏留档，确认从上行到下行的完整链路无隐患。
