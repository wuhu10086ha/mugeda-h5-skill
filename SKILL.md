---
name: mugeda-h5-skill
description: Build, replicate, fix and publish Mugeda （木疙瘩） H5 interactive works, especially catch games. Use for new-client versions, account/quota checks, preview testing, and submission packs.
---

# Mugeda H5 Skill

## Start: account and quota first
- Confirm whose account: each client uses their own Mugeda account. Saved login replacement must be warned; credentials only via Secure Vault, never in chat/memory.
- Before building check: nickname, membership type, works used/limit, publish count, export count, storage, traffic. Free accounts often 15 works / 5 publishes / 2 exports.
- Works full: screenshot works list for client to choose deletion. Deleting to recycle bin does NOT free quota; permanent deletion needs SMS verification from client. Never delete/modify other works unasked.
- Never pay/upgrade, buy templates/materials, or publish without explicit go. Publish quota is scarce: batch all changes, preview-verify, save draft, publish once on explicit confirmation.

## New client = new version
- Every client version must differ from all previous: theme, layout, background, character, items, colours. Reusing lion/background/assets across clients is a defect the user will catch.
- Show polished UI options first when taste is uncertain (3 options). If user supplies reference image, match its layout exactly, not approximately.
- Assets must be clear/sharp, full-bleed 640x1030, no white border/frame, no broken images. Pixel/blurry style only if explicitly chosen and still crisp.
- Character variants: e.g. full-body lion vs lion head only; open/closed mouth pair generated from same image.

## Standard catch-game spec (confirm per client)
- 640x1030, adaptation "包含" (contain), hide page-turn icon, click/keyboard page-turn off.
- Home: title, character, 开始游戏 / 游戏规则 buttons.
- Rules popup: drag to move; yuanbao +5, hongbao +1, bomb -5; 40s, 30 points to pass; 知道了 closes.
- Same-page countdown 准备开始 3/2/1, no circle/background, no page jump.
- 40 seconds, timer + orange progress bar shrinking, score red, initial 0.
- Items independent cycles (yuanbao ~2.6s, hongbao ~2.9s, bomb ~3.2s), independent random x, anti-repeat scoring, whole-body/head collision, caught disappears immediately, missed disappears near feet.
- Floating text red, staggered (+5 upper-left, +1 centre, -5 upper-right), never overlapping, sign matches score delta.
- Character draggable horizontally, mouth opens/closes ~0.83s or drag-open/release-close; closed overlay follows without blocking drag.
- Result: red score, >=30 "开宝纳福，手气不错", <30 "食票不足，再接再厉", 再玩一次 resets via countdown, 返回首页. Buttons native, centred, stable; script must not reposition buttons.

## Implementation lessons
- Global-script single-page state machine works well: home image native full-screen, script DOM overlay for rules/game/result. Note canvas then shows mainly homepage; logic edits go in script.
- Script image URLs break easily (broken icons, score 1999-type residue): use material-library URLs, verify in preview screenshot, not editor only. Export mode original assets avoids blur.
- Collision: read coordinates from moving element itself, not animation group (group top does not follow keyframes). Or poll in script ~50ms.
- Logic expressions need double braces {{a.top}}, {{rand1}}; unbracketed silently fail. Formula-linked left is overwritten by keyframes; set random left via property-change behaviour too.
- Reset item by writing top back + new random left; never jump timeline frame.
- Delete superseded groups/helpers, do not hide: hidden residue shows duplicates/stray digits.
- Preserve item aspect ratios; verdict text natural width (forced width stretches).
- Result background/card must match buttons/score bounds exactly; check in preview.

## Replication across accounts
- Write checklist from working version first: pages, positions, sizes, text, expressions, triggers, resets, lessons. Rebuild 1:1 against it, audit item by item before preview link. Never rebuild from memory.

## Preview and publish gates
- Preview link format: https://www.mugeda.com/client/content_preview.html?id=XXXX (free, unpublished).
- Full playtest before delivery: rules open/close, countdown, each item score+float, drag/mouth, 40s result, both verdict branches (temporary threshold allowed if restored to 30 and re-saved), replay, home, buttons idle 10s no flicker. Ideally two full games.
- Screenshot home + game page and show user; user judges by screenshot/link, not claims.
- Publish only on explicit go for that version; stop means stop. After publish play formal link, report watermark (learning edition), browse limits, quota before/after.
- Progress: report % + done/remaining/blockers; Bark user on done or stuck >5 min if configured.

## Submission pack
- Folder 学号+姓名+作品名称 (title-only until identity supplied), Word with formal link + QR, QR PNG, demo MP4 labelled synthesized if not literal recording, UTF-8 zip flags, distinct version filenames, no internal labels （新客户版/原图版） inside or outside.
- Superseded packs named do-not-forward; material change = new version, never silently replace.

## Beyond catch games: other H5 types built
- Product/brand interactive ad (Canva app, 10 pages): cover -> scene -> style -> colour -> title/sticker -> layout -> poster/save/share -> collaboration -> features -> CTA/replay. Pattern: choice-driven assembly, each choice visibly changes next page, ending poster + CTA.
- Public-welfare story H5 (wildlife, 11 pages): cover -> choose animal -> mini-games -> facts/danger -> name pledge input -> poster with name -> ending/replay. Replicate structure/flow of reference, never copy its assets/text/music.
- General assignment shape: pages <=12, mobile portrait 640x1008/1030, two-way interaction, submit published link + QR in Word, demo MP4, folder 学号+姓名+作品名称.

## Page/state construction pattern
- Pre-render each state 640x1030 at 1280x2060, upload base + transparent full-screen patches at (0,0,640x1030), patch opacity 0, hotspots set opacity/jump. Mutually exclusive patches; fade-in works.
- Shape+text hotspot pairs both need show/hide behaviours, else invisible clickable residue.
- Text input + display: formula association ""+关联属性 works for name-on-poster.
- Avoid paid assets/counters/WeChat auth/custom domains/analytics/AI add-ons unless tested and authorized; free tier limits surface late, state them at start.
- Collapse 智能客服 via 收起客服 in editor to reclaim canvas.
- Swipe page-turn cannot be disabled in Mugeda; design so swipe bypass does not break state (native positions, no script-placed buttons).
- Publish flow: 待确认 -> 确认发布 -> 已发布 self-confirmation. Learning edition watermark "该作品仅供学习使用"; free trial removes watermark but caps publishing.
- Export HTML quota exhausts fast; exported package patching: never resize sprite sheets, verify deployed copy outside, label local replica vs Mugeda preview/export with versioned links.
- Demo video: locally synthesized walkthrough must be labelled as such, match final rules/score, phone-mode framing, music icon in frame; BGM chosen from candidates by user, check licence/attribution.
- Taste gate: show 3 polished style options before full build; card-stacked/generic premium rejected. Music/layout/hero chosen from candidates, never swap full set unapproved.
