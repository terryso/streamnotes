---
title: "Choosing a Live Ingest Protocol: RTMP, Enhanced RTMP, SRT, and WHIP Compared"
seoTitle: "Live Ingest Protocol Selection: RTMP, Enhanced RTMP, SRT & WHIP"
description: "Your live ingest protocol governs uplink stability, video codec support, and latency from the venue encoder or browser to the cloud. This guide compares RTMP, Enhanced RTMP, SRT, and WHIP (RFC 9725) across transport behavior, weak networks, and firewall traversal, with a pre-event test checklist."
pubDate: 2026-12-31
draft: false
category: selection
tags: [Ingest Protocol, RTMP, Enhanced RTMP, SRT, WHIP, Enterprise Live Streaming]
tldr:
  - "Ingest (uplink) and delivery (playback) are decoupled at the cloud media tier; switching ingest protocols will not automatically change viewer players, but it directly affects uplink resilience, codec choices, and end-to-end latency."
  - "Stick with RTMP/RTMPS for stable wired uplinks and standard H.264 workflows; evaluate Enhanced RTMP when you need H.265 or AV1 bandwidth savings while keeping TCP compatibility."
  - "Choose SRT (UDP + ARQ) for cross-border uplinks, unstable cellular networks, or multi-language audio tracks, tuning its latency buffer to link RTT and confirming UDP firewall rules in advance."
  - "Choose WHIP (RFC 9725) for browser-native zero-install publishing or sub-second interactive ingest, understanding that WebRTC congestion control favors low latency over picture sharpness under packet loss."
faq:
  - q: "If I switch ingest from RTMP to SRT or WHIP, will viewer playback latency drop immediately?"
    a: "Not automatically. End-to-end latency is the sum of capture/encoding, uplink ingest, cloud transcoding/packaging, and viewer playback delivery. If viewers still watch over standard HLS, moving ingest to WHIP only trims a fraction of a second to roughly a second on the uplink while playback segmentation remains the main bottleneck."
  - q: "What is the real difference between Enhanced RTMP and classic RTMP?"
    a: "Enhanced RTMP keeps the familiar RTMP/TCP connection model and port compatibility while adding standardized FourCC signaling for modern codecs such as H.265 (HEVC), AV1, and VP9, along with HDR metadata and multi-track capabilities. Because it still runs over TCP, however, it does not eliminate TCP head-of-line blocking on high-loss or high-RTT uplinks."
  - q: "Should SRT latency be set as low as possible?"
    a: "No. SRT recovers lost UDP packets using ARQ retransmissions within a configured latency window. If that window is smaller than several times the round-trip time (RTT) to the ingest server, retransmitted packets arrive too late and get dropped, causing artifacts or freezes. Measure link RTT first and leave enough headroom for retransmissions."
  - q: "Which ingest protocol passes strict corporate firewalls most easily?"
    a: "Usually RTMPS over TCP port 443. Both SRT and WHIP rely on UDP by default; if an office or venue firewall blocks outbound UDP or rate-limits unknown UDP flows, you will need firewall allowlist rules in advance or a TCP/TLS TURN relay for WHIP."
sources:
  - title: "IETF RFC 9725: WebRTC-HTTP Ingestion Protocol (WHIP)"
    url: https://www.rfc-editor.org/rfc/rfc9725.html
  - title: "SRT (Secure Reliable Transport) Open-Source Project and Documentation"
    url: https://github.com/Haivision/srt
  - title: "Enhanced RTMP Specification (Veovera)"
    url: https://github.com/veovera/enhanced-rtmp
  - title: "OBS Studio: SRT Protocol Streaming Guide"
    url: https://obsproject.com/kb/srt-protocol-streaming-guide
related:
  - live-latency-protocols
  - obs-streaming-settings
  - live-weak-network-optimization
  - live-backup-failover
---

When an enterprise broadcast suffers from buffering, blocky video, or dropped international uplinks, teams often start by lowering the bitrate or blaming the CDN. Yet the fault frequently sits in the very first mile: the ingest protocol. Ingest is what carries audio and video from your encoder, switcher, or browser into the cloud entry point. If that first mile breaks down, no amount of downstream transcoding or edge capacity can repair what viewers see.

## Separate Ingest from Playback Delivery

An enterprise live pipeline has two distinct halves: **ingest (contribution)** from the venue encoder to cloud media servers, and **delivery (playback)** from the cloud CDN to viewer players. Because cloud media servers decouple the two halves, they optimize for different goals:

- **Ingest focuses on**: packet-loss recovery on the uplink, high-quality codec support, multi-track audio and encryption, and getting through venue firewalls.
- **Delivery focuses on**: high-concurrency distribution cost, browser and app compatibility, fast startup time, and target playback latency (for playback latency mechanics, see [Where Live Streaming Latency Comes From: RTMP, HLS, LL-HLS, and WebRTC](/en/articles/live-latency-protocols/)).

A broadcast can easily combine SRT ingest with HLS/FLV playback, or WHIP ingest with WebRTC playback. Do not let viewer-side player constraints dictate what you run on the uplink.

## Core Differences Across the Four Main Ingest Protocols

Most enterprise live teams and broadcast production crews end up choosing among classic RTMP, Enhanced RTMP, SRT, and WHIP. Their differences come down to transport layer, codec extensibility, and weak-network behavior:

| Dimension | RTMP / RTMPS | Enhanced RTMP | SRT | WHIP (RFC 9725) |
|---|---|---|---|---|
| Transport | TCP (1935 / 443) | TCP (1935 / 443) | UDP + ARQ recovery | WebRTC (SRTP/UDP, TURN fallback) |
| Container & codecs | FLV; standard H.264 / AAC | Extended FLV; H.265 / AV1 / VP9 & multi-track | MPEG-TS; codec-agnostic, multi-track audio | RTP; H.264 / VP8 / VP9 / AV1 / Opus |
| Encryption | TLS via RTMPS | TLS via RTMPS | Native AES-128 / AES-256 | Native DTLS-SRTP |
| High-loss / high-RTT behavior | TCP head-of-line blocking; stalls or latency buildup | Same as RTMP (TCP-bound) | Tunable ARQ window; strong on lossy & cross-border links | Favors low latency; drops bitrate/resolution under loss |
| Firewall friendliness | High (RTMPS on TCP 443) | High (same as RTMP/RTMPS) | Medium (requires outbound UDP) | Medium (needs ICE/STUN/TURN) |
| Typical publishers | OBS, hardware encoders, mobile SDKs | Modern OBS, FFmpeg, supporting cloud ingests | Hardware encoders, OBS, broadcast contribution units | Native browsers, OBS 30+, WebRTC publishers |

Each protocol has clear boundaries in production:

- **RTMP / RTMPS** remains the most mature default. Virtually every software encoder, hardware switcher, and cloud platform supports it out of the box, which keeps troubleshooting straightforward. Its limitations are age and transport: classic FLV/RTMP does not standardize H.265 or AV1, and TCP congestion control plus head-of-line blocking struggle when packet loss rises or RTT stretches across regions.
- **Enhanced RTMP**, driven by the Veovera community, keeps the RTMP/TCP connection workflow and port-443 traversal intact while adding standardized FourCC support for H.265, AV1, VP9, HDR metadata, and multi-track audio/video. It solves codec and container aging—not TCP's behavior on unstable uplinks.
- **SRT (Secure Reliable Transport)** is built specifically for high-quality contribution over unpredictable public networks. Running over UDP with selective ARQ retransmissions inside a configurable latency window, it pairs packet recovery with native AES encryption and `streamid`-based routing/authentication. Because it typically carries MPEG-TS, SRT handles H.265 mezzanine feeds and multi-language audio tracks cleanly.
- **WHIP (WebRTC-HTTP Ingestion Protocol)** became an IETF standard in March 2025 (RFC 9725). It standardizes WebRTC ingest signaling using simple HTTP POST/DELETE requests, replacing vendor-specific WebRTC publishing APIs. Its standout strengths are **zero-install browser publishing** and **sub-second ingest latency**, at the trade-off that WebRTC congestion control prioritizes timeliness over sharpness when networks jitter.

## Matching Protocols to Enterprise Scenarios

If you are deciding whether to stay on RTMP or move to another protocol, map your event to these four scenarios:

1. **Fixed studio or conference room on a clean wired line (standard 1080p H.264)**: Staying with **RTMPS** is usually the safest call. When packet loss is near zero and RTT is low, TCP is not a bottleneck, and TCP port 443 minimizes last-minute venue firewall surprises.
2. **Lower uplink bitrate or 4K/HDR needed, but the venue only allows TCP 443**: Evaluate **Enhanced RTMP** with H.265 or AV1—provided both your encoder and cloud ingest endpoint explicitly support the codec (for codec trade-offs, see [Video Codec Selection for Enterprise Live and VOD: H.264, H.265 (HEVC), and AV1](/en/articles/video-codec-selection/)).
3. **Cross-border contribution, outdoor cellular (4G/5G bonding), or multi-language audio feeds**: Choose **SRT**. On links with sustained packet loss or 100 ms+ RTT, SRT recovers dropped packets within a fixed latency budget instead of suffering TCP throughput collapse. MPEG-TS multi-track audio also aligns well with [Multi-Language Simultaneous Interpretation for Enterprise Live Events](/en/articles/live-simultaneous-interpretation/) and [Live Streaming Weak-Network Optimization](/en/articles/live-weak-network-optimization/).
4. **Remote guest publishing from a browser, interactive call-ins, or ultra-low-latency events**: Choose **WHIP**. Presenters can go live with a browser link and a short-lived bearer token instead of installing and tuning OBS, while desktop crews using OBS 30+ can publish to any RFC 9725-compliant ingest endpoint.

## Four Engineering Checks Before Switching Protocols

A better protocol still fails on show day if the surrounding stack is not aligned. Verify four details before committing:

### 1. Cloud Ingest and Transcoding Compatibility

Look past marketing checkboxes like "SRT supported" or "WHIP supported." For SRT, confirm the handshake mode (typically encoder as Caller, cloud as Listener), exact `streamid` syntax, and whether H.265 or multi-track audio passes through to transcoding. For WHIP, verify bearer token authentication, Opus audio handling, and whether the cloud automatically transcodes the stream into broadly compatible H.264/AAC outputs for viewers.

### 2. Venue Firewall and NAT Policies

Corporate offices and hotel ballrooms frequently allow only outbound TCP 80/443 by default. Before relying on SRT, confirm with venue IT that outbound UDP ports to the ingest endpoint are open and not throttled or prematurely timed out by NAT gateways. For WHIP, check whether a TCP/TLS TURN relay is configured as a fallback when direct UDP ICE fails.

### 3. Encoder Tuning and Buffer Headroom

Optimal encoder settings vary by protocol. With SRT in OBS or hardware encoders, set the `latency` parameter based on measured RTT to the ingest server (leaving several times RTT for retransmissions rather than forcing it down to a few tens of milliseconds), and reserve extra uplink bandwidth headroom for retransmission overhead. For baseline bitrate, GOP, and encoder tuning, see [OBS Streaming Settings: Bitrate, Resolution, Keyframe Interval, and Encoder Choice](/en/articles/obs-streaming-settings/).

### 4. Dual-Protocol or Redundant Failover Design

For high-stakes events, avoid betting everything on a single transport. A common pattern is **primary SRT + backup RTMPS**: the primary feed takes advantage of SRT's weak-network resilience, while the backup RTMPS feed over TCP 443 can take over immediately if a venue network change suddenly blocks UDP. For overall redundancy architecture, see [Enterprise Live Streaming Failover: Backup Ingest, Switching, and Stream Recovery](/en/articles/live-backup-failover/).

## Pre-Event Stress Test and Integration Checklist

Run a continuous 30-minute test from the actual venue network 24 to 48 hours before going live:

- **Link baseline**: Measure average RTT, jitter, and packet loss to the target ingest endpoint, and verify real uplink bandwidth is at least 1.5× to 2× your total stream bitrate.
- **Port verification**: Test with the production protocol and final credentials to ensure firewalls do not block UDP (SRT/WHIP) or non-standard ports.
- **Stream inspection**: Confirm received resolution, frame rate, A/V sync, keyframe interval (GOP), and multi-audio track mapping at the cloud ingest monitor.
- **Fault drill**: Unplug the primary Ethernet cable for 10 seconds and switch to the backup uplink to verify encoder auto-reconnect and cloud failover behavior.
- **End-to-end playback check**: Do not stop at a green status indicator in the encoder; watch the live output on cellular 5G, office Wi-Fi, and desktop browsers to confirm the entire pipeline holds up.
