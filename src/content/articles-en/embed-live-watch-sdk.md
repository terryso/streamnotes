---
title: "How to Embed Enterprise Livestreams in Your Own Website or App: Choosing a Watch Page, Player, or SDK (with POLYV Developer Tools)"
seoTitle: "How to Embed Enterprise Livestreams in Your Site or App"
description: "To keep a livestream on your own website or app, should you use a hosted watch page, embed a player, or integrate a full SDK? This article compares three integration depths by goal, identity, and interaction needs, offers a go-live checklist, and shows how to choose among the capabilities published on POLYV's developer site."
pubDate: 2026-12-01
category: selection
tags: [Watch page, Player, SDK, Enterprise livestreaming, POLYV]
promo: true
cardTitle: "How to Embed Enterprise Livestreams in Your Own Website or App: Watch Page, Player, or SDK"
cardDescription: "Hosted watch page, player-only embed, or a full watch-page SDK? How to choose by goal, identity, and interaction needs, plus what to verify before going live."
tldr:
  - "Start by choosing an integration depth: use the platform's hosted watch page, embed only a player in your own page, or use a watch-page SDK to recreate the full viewing experience on your site or in your app."
  - "The video, chat, check-in, and guest linking usually travel on different channels. A player-only embed often omits interactions, so plan for a watch-page SDK or an interaction SDK at the same time."
  - "Hand off identity on the server: exchange an already signed-in user for a short-lived viewing credential. Do not put keys or long-lived tokens in front-end code or in an app binary."
  - "POLYV's developer site documents a Web watch-page SDK, a Web live player, a Web interaction receiver SDK, plus mini-program, multi-scenario mobile, and WebView SDKs. Pick what you need; you do not have to integrate the full stack on day one."
faq:
  - q: "We only need one product launch on our website. Do we have to integrate an SDK?"
    a: "Not necessarily. If the main goal is to put the picture on your own domain on time, a hosted watch page or a player-only embed is often enough. Evaluate a watch-page SDK when you must keep the site login, customize the page layout, or fold chat, surveys, and registration into an existing page. Write down which capabilities must stay on your own pages, then choose the depth."
  - q: "What is the difference between wrapping the official watch page in an iframe and building our own?"
    a: "An iframe is fast to ship, but the domain, login, and page structure still follow the watch page, and you have to deal with sizing, fullscreen, and mobile layout. Building your own page, or customizing one from a watch-page SDK, lets you unify the player, interactions, and site navigation—but you own upgrades, compatibility, and accessibility. The HTML Standard also describes sandboxing and permissions policy for iframes; check those constraints before you embed."
  - q: "Can we just open the watch page in a WebView inside our app?"
    a: "Yes, as a starting point, especially to prove the flow. System WebViews often differ on background playback, picture-in-picture, fullscreen, and gestures, so a production app usually needs a native player or a vendor WebView component that fills those gaps. POLYV's published mobile WebView SDK is meant for this case: when you embed its SaaS watch page, or a page customized from its Web watch-page SDK, the page can call extensions such as picture-in-picture and background playback."
  - q: "How do we start evaluating POLYV's watch pages and SDKs?"
    a: "Open an account on POLYV's website, review the capabilities on the developer site, and rehearse with the Web live player or a hosted watch page. If you need chat, guest linking, or a custom interface, try the Web watch-page SDK and its open-source demo. For a solution review, book an advisor through the website's contact options (such as 400-638-8883 in China)."
sources:
  - title: "POLYV Developer Center (in Chinese)"
    url: https://www.polyv.net/dev
  - title: "Live streaming concepts (POLYV Help Center, in Chinese)"
    url: https://help.polyv.net/live/solution/
  - title: "HTML Living Standard: The iframe element (WHATWG)"
    url: https://html.spec.whatwg.org/multipage/iframe-embed-object.html
  - title: "OWASP Authorization Cheat Sheet"
    url: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - title: "OpenID Connect Core 1.0 (OpenID Foundation)"
    url: https://openid.net/specs/openid-connect-core-1_0.html
related: [miniprogram-live-guide, live-access-control, live-interaction-design, enterprise-live-apaas]
---

Putting a livestream on your own website, learning platform, or app is rarely just a matter of knowing how to push a stream. The usual goal is to keep viewers from leaving your domain: the login session stays, registration data stays, and the page still looks like yours. Integrating a full SDK on day one often means a long build and a lot of wiring. Using only a vendor watch URL, on the other hand, gives up the navigation and account system you already have. The first decision is how deep to integrate.

> A watch entry point decides three things: where the picture plays, where interaction happens, and where identity comes from. You can connect them in stages; you do not have to do all three at once.

## 1. Decide what must stay yours: a hosted page, a player, or the full experience

Choose by what has to remain inside your own interface, not by the name of a product. Most teams fall into one of three depths, and it is fine to start shallow and go deeper later.

| Depth | What you get | Best suited for | Decide up front |
|---|---|---|---|
| Hosted watch page | Playback, chat, and common interactions, with the shortest path to launch | Internal training, time-pressed launches, proving the flow | Domain, login, and page structure follow the watch page; branding options are limited |
| Player-only embed | The picture plays on your page, and you control the layout | Pages built around text or documents, with light interaction needs | Chat, check-in, and guest linking will not appear unless you add them or drop them |
| Watch-page SDK / interaction SDK | Playback plus interactions on your site or in your app, with a customizable UI | You must keep site login, navigation, and visual style, or fold the livestream into an existing business page | Higher build and upgrade cost; plan for integration tests and regression checks |

If the event is mainly a document or slide presentation plus the presenter's camera, the watch page also has a layout choice. POLYV's help center describes two common patterns: a three-pane layout that puts documents, a whiteboard, or the desktop on the main stage, the camera on a side pane, and keeps a chat area—better suited to enterprise training and classrooms; and a video-only layout of a main stage plus chat, more typical of launches, annual meetings, or recruiting streams. Lock the layout first, then decide whether a hosted page is enough or you will implement the same structure yourself. For a low-code approach to a branded live room, see [enterprise live aPaaS](/en/articles/enterprise-live-apaas/).

## 2. Picture and interaction are often two pipelines; do not assume a player embed includes chat

Once a player is on the page, chat, surveys, and check-in do not appear automatically. In a typical livestream, audio and video are pulled from a CDN; check-in, surveys, prize draws, product cards, and announcements usually travel over a separate long-lived connection; guest linking and hand-raising also involve real-time communication and a sidecar (bypass) live stream. POLYV's "Live streaming concepts" guide draws three lines for these capabilities, and the same split applies to most enterprise live systems: integrating only playback means you have connected just one of the lines.

So if Q&A and polls must live on your own page, name an interaction SDK or a full watch-page SDK in the plan, instead of bolting on a third-party chat box later. For how chat, Q&A, polls, and prize draws each serve a different job, see [designing live interaction](/en/articles/live-interaction-design/). When you only need the picture placed reliably in the page, a standalone live player is lighter. POLYV's developer site describes its Web live player as the option "when you only need live viewing," and says it can choose a playback mode from the runtime environment—a fit for a marketing page on your site, or for a page that already has its own interaction area.

## 3. Hand off identity and access on the server

When viewers are already signed in to your website or app, the worst approach is to issue a second viewing password, or to bake a long-lived key into front-end code, config files, or the app binary. The sound sequence is: authenticate in your own account system, have your server request a short-lived viewing credential from the live service, and validate it when playback starts or the viewer enters the room. Authorization must be checked on the server for every request, not trusted from a hidden page parameter. The OWASP Authorization Cheat Sheet is explicit: deny by default, and check permission on each request. If the organization already has a single sign-on system, OpenID Connect can carry that identity into the live room; for allowlists, expiring links, and related design, see [access control for enterprise livestreams](/en/articles/live-access-control/).

Agree on branding early as well: logo, primary color, a pre-roll image or video, and whether your own navigation stays visible. A hosted watch page usually lets you change a skin and show or hide some modules. An SDK you customize gives more control over the interface, but you have to keep the layout from regressing after upgrades. In either case, issue playback URLs and keys per event and revoke them afterward; do not hard-code them into a long-lived page template.

## 4. Choose by client, then walk a go-live checklist

The web is the most common starting point. POLYV's developer site publishes three layers of Web capability that roughly match the depths above. The Web watch-page SDK is for building a full watch page with live and replay playback, interactive chat, and guest linking, and it ships an open-source demo whose features and interface match the vendor's SaaS watch page, which you can customize. If you only need viewing, you can integrate the Web live player. Prize draws, red-packet rain, a product catalog, card pushes, quizzes, surveys, check-in, and announcements come from the Web interaction receiver SDK, which also includes a demo that matches the SaaS interaction features. Channel creation, viewing management, and interaction settings can be wired into your own back office through the live server API or the live Java SDK.

Mini programs are a separate path, with different capabilities and constraints; do not copy a Web SDK decision onto them unchanged. POLYV offers a mini-program watch-page SDK (native WeChat mini programs and uni-app) and a live player that only handles viewing. For how to choose among WeChat's own push/pull components, plugins, and third-party SDKs, see the [mini-program live integration guide](/en/articles/miniprogram-live-guide/).

On native apps, decide first whether you need a native experience or can start with an embedded page. POLYV's multi-scenario mobile live SDK covers Android, iOS, and HarmonyOS, as well as uni-app and React Native, with demo projects for mobile going-live, a cloud classroom, and live commerce that you can customize. If you first embed an existing watch page in the app, its mobile WebView SDK can, when you embed the SaaS watch page or a page customized from the Web watch-page SDK, call extensions such as picture-in-picture and background playback. If VOD replays should also stay in your app, the same developer site lists Web and mobile VOD players (including encrypted and unencrypted titles, and online and offline playback). Plan that entry together with the live one.

Use this checklist once at kickoff and again before going live:

- What must stay on your own pages for this event: the picture, interactions, login, or all of them? Are you treating a future wish list as a requirement for the first release?
- Where does identity come from, who issues the credential, and how does it expire after a timeout or sign-out?
- Will the web, mini-program, and app clients share one room and one registration record? Which SDK layer does each client use?
- Is the layout three-pane or video-only? Will replay reuse the same entry point and permissions?
- Have you tested iframe or WebView fullscreen, autoplay, background playback, and permissions policy on real devices?
- Are keys, application identifiers, and callback URLs only on the server, with none in plaintext in docs or logs?

You can deepen the integration in steps: run an internal training first on a hosted watch page or a player, then replace the high-traffic website or app entry with an SDK. That keeps your brand and accounts, without turning the first livestream into an oversized engineering project.
