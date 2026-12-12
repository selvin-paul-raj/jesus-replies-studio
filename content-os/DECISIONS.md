# Jesus Replies — decisions and authorizations

Authority comes only from Selvin's own chat messages. Newest last.

| id | date | decision | source |
|----|------|----------|--------|
| DEC-JR-001 | 2026-10-03 | Test slots 08:00 and 20:30 IST, same slot on Instagram and YouTube | Selvin in chat |
| DEC-JR-002 | 2026-10-03 18:48 IST | Standing authorization for the weekly loop: "Keep the weekly batch -> scheduling -> publication -> analytics -> next-week learning loop autonomous." | config/content-os.json autonomy.standing_authorization |
| DEC-JR-003 | 2026-10-05 | QA-passed episodes go straight to the queue (Selvin: "continue") | config/content-os.json autonomy.auto_queue_on_qa_pass |
| DEC-JR-004 | 2026-10-05 | NEEDS_GENERATION slots keep their reserved id and schedule once it passes QA (referred to as DEC-018 in older files) | weekly authorization.json |
| DEC-JR-005 | 2026-10-11 20:48 IST | **Full autonomy, human gate removed.** Quote: "dont stop it continus complete automous running system i wnat it bi-weelky review it and enhance the content and enagament , qually and follow ups and crack chnaging algorthim of thsoe social medias build life long running system self correction , feeadbackloop system" | config/content-os.json autonomy.full_autonomy; config/publishing-rules.json require_human_approval=false |
| DEC-JR-007 | 2026-10-16 15:00 IST | **Deep-review fixes:** original music, BSB instead of NIV, 50-62 s / 75 s ceiling, honesty line, crisis gate (held for human review), learning loop on IG+YT with stalls excluded and n>=8, verse card as Story, one slot table. Quote: "COMPLETE DEEP UNDERSTANDING AND REVIEW AND SOLUTION" + "you do anything use anything for it" | CEO fix plan 2026-10-16; branch ceo/deep-review-fixes |

## DEC-JR-005 in practice

- An episode that passes every automated gate (NIV verse verbatim check, originality, render
  QA, package QA, hosted-asset check, Buffer draft read-back) is APPROVED under the standing
  authorization and scheduled into its reserved slot on Instagram and YouTube by the content
  OS distributor. No gate was removed except the human one.
- `jr-daily-generate.yml` runs daily at 05:00 IST and prepares reserved episodes for slots up
  to 3 days ahead, then authored spares.
- Self-correction: failed episodes get bounded automatic repairs (max 3): verse wording
  re-synced to the NIV source, broken renders re-rendered, package fixes (hashtag count,
  title length, missing reference), transient hosting/Buffer retries. Unrepairable ones are
  marked exhausted and their slot is filled from READY spares; the plan is re-hashed and
  re-authorised under this decision (previous authorizations kept in
  `authorization-history.json`).
- Feedback loop: Buffer analytics -> `content-os/learnings.json` -> STRATEGY.md auto block ->
  every new brief. Bi-weekly review on even ISO weeks.
- Limits: never spends money, never changes the Buffer plan, never deletes a published post,
  held episodes (JR-0035, JR-0036) stay held.

## DEC-JR-006 — 2026-10-16 Instagram audit changes (under DEC-JR-005 bi-weekly-review autonomy)

Requested by Selvin (main chat, 2026-10-16 14:05 IST: "use [instagram-skills] and complete deep research and analysis of my jesusrepliesofficial completely").
Applied now (hooks/captions/strategy only; no profile, money or new post types):
1. Fixed duplicate hashtag block (caption_text no longer appends tags when the caption already ends with them).
2. Package QA from JR-0064: no hashtags inside the caption body; no engagement-bait phrases.
3. STRATEGY.md: follow-conversion line, small specific comment questions, one send line, searchable phrase in first 2 lines, rotating sized 5-tag sets, avoid "waiting/unanswered prayer" angle for now.
Proposed, waiting on Selvin: display name + bio rewrite, link swap, category label, pins/highlights (need the @jesusrepliesofficial login), and stopping/reshaping the daily Bible photo posts on Instagram (avg 29 views, cluttering the grid).

## DEC-JR-007 — 2026-10-16 deep-review fixes (CEO, under Selvin's 15:00 IST go-ahead)

1. **Music:** the third-party track is removed from rendering and from the repo; 5 original tracks
   (`public/audio/bgm-01..05.mp3`, made by `scripts/audio/make_bgm.py`, ~-20 LUFS, loopable) rotate
   by a hash of the episode id. Licence notes: `public/audio/LICENSES.md`.
2. **Length:** `config/publishing-rules.json` duration is the only setting: target 50-62 s, ceiling
   75 s. The validator estimates length before rendering and rejects anything over the ceiling.
3. **Scripture:** Berean Standard Bible (public domain) bundled at `data/bible/bsb.json`; verbatim
   check is local; Bible Gateway scraping removed; labels say (BSB); daily cards move to release
   `bible-posts-v2` (must be built once with the "Build Bible Posts" workflow).
4. **Honesty line** on every caption and YouTube description from JR-0064: "An imagined reply. The
   Scripture is quoted as written." "answered in His words" -> "answered from Scripture".
5. **Crisis gate:** self-harm / suicide / abuse themes, or a Jesus line that promises outcomes, gives
   medical/financial advice or adds doctrine, are HELD_FOR_REVIEW: never hosted, never sent to Buffer,
   never auto-approved; a READY spare fills the slot. Release only with
   `jr_daily.py release-review EID --by NAME --evidence "words"`; released ones must carry "If you are
   in danger, please reach a local crisis line."
6. **Learning loop:** IG Reels with reach below followers (`config/content-os.json`
   analytics.instagram_followers) are stalls, excluded from content learning; each episode is scored on
   the mean IG/YT view percentile; a rule needs n>=8. Old avoid rules (confession hook, worried, Isaiah)
   are gone.
7. **Daily verse** posts as an Instagram Story (`daily_verse.instagram_post_type`), 06:37 IST.
8. **Slots:** one table, `publishing-rules.json` slots 08:00 / 20:30 IST; crons moved off :00.
9. Every workflow that writes to main has a concurrency group.

Queued episodes JR-0047..JR-0063 were already rendered and in Buffer before this change; they keep
their NIV text, old captions and old music until replaced (not touched automatically).


## DEC-JR-008 — Master plan adopted (2026-10-16)
Selvin's Jesus Replies Master Plan (via CEO, 15:56 IST) replaces the CEO fix plan where they differ. Slice (a) done: caption order (hurt + search phrase, story/reply/verse BSB, small question, send line, honesty line, series line, 5 tags) and the 14-a-week topic mix (heartbreak 5, burnout 3, jealousy 3, family/illness 2, faith doubt 1, trivia 0; 2 Real-question Fridays inside it) written into STRATEGY.md and config weekly_mix. Queued JR-0047..JR-0063 untouched pending Selvin.

## DEC-JR-009 — Old queued versions swapped for fixed ones (2026-10-16)
Selvin said yes (15:54 IST, via CEO) to replacing queued old-version episodes and clearing parked drafts. JR-0047..JR-0063 source files converted to BSB with (BSB) labels, the honesty line, "answered from Scripture", and no comment bait (scripts/migrate_v2_queue.py). Workflow jr-swap-fixed.yml re-renders them with the original music, uploads to new release tags (old assets kept), then edits the SAME Buffer posts in the SAME slots; drafts stay drafts. The 11 parked IG drafts (JR-0052..58, JR-0060..63) are the next fortnight's episodes, so they are swapped to fixed versions rather than deleted; JR-0036 (held) and JR-0038 drafts untouched pending CEO. Published posts never touched. Ledger: content-os/requeue-2026-10-16.json.

## DEC-JR-010 — Evidence playbook on top of the master plan (CEO, 2026-10-16 16:45 IST)
Selvin's STRATEGY.md playbook wins where it differs from the master plan. Length now 45-55 s target, 60 s hard ceiling (config/publishing-rules.json). JR-0047..JR-0051 rewritten to the 7-beat story template (hook, detail, validate, turn, BSB verse, payoff, one CTA) at 44-49 s estimated, with new captions (search phrase, small question, send/save line, honesty line, series line) before swapping; the 67-74 s re-renders are never swapped in. Slots move to 07:30 / 17:30 IST after the current queue clears; hooks, variation, CTA rotation, Stories, series and the 30-day test follow as later slices.


## DEC-JR-011 — Bi-weekly growth review (2026-10-18, autonomous under DEC-JR-005)
- 2026-10-18 Hook rule R1 "hidden feeling" adopted (JR-0045, JR-0020, JR-0040, JR-0046); EXP-004 started, read 2026-11-01. EXP-001 folded in.
- 2026-10-18 R2: de-emphasise "worried about the future" episodes (JR-0024 247, JR-0037 198 IG views; flagged 2026-10-11 too).
- 2026-10-18 R3/R4: send line names one person, no "type a prayer"; YouTube comments (32 vs IG 4) answered from Studio by the review.
- 2026-10-18 EXP-002 concluded: platforms disagree (IG night +18%, YT morning 3.5x), both slots kept.
- 2026-10-18 JR-0052..JR-0059 rewritten to 47-54 s estimated (7-beat template, R1 hooks, new captions, rotated mid hashtags) so the stuck fixed-version swap (tag jr-fix-2026-10-16-d) can run; Instagram had no scheduled post Oct 19 20:30 - Oct 22 20:30 (7 slots parked as drafts).
- 2026-10-18 Root-cause fixes: release_episodes.py failed every batched swap ("AMBIGUOUS existing release", run 39048554952) because it demanded the exact asset set; it now accepts a subset/superset batch and keeps other episodes' manifest rows. ready-buffer.json now reports scheduled_by_platform and parked_drafts_by_platform (it said 15 while Instagram had 3 real future posts).
- 2026-10-18 New content-os/review-rules.json, embedded in every brief as review_rules (pipeline.brief).
- 2026-10-18 Root-cause fix for the recurring Buffer 24h RATE_LIMIT_EXCEEDED (again at 10:22 IST today): Distributor.reconcile now reads open posts from the one per-platform list call it already makes, and only falls back to a single-post read when the post is missing from the list, the list failed, or the run has already changed Buffer. Test T04cListCache added; 108 tests pass.
- 2026-10-18 analytics.instagram_followers 68 -> 88 (public profile count read during the review; +20 in 2 days).

## DEC-JR-012 — Faith-framing rule R5 and Diwali pull (2026-10-29, Selvin in chat)
Selvin (2026-10-29 11:53 IST), after a YouTube comment objecting to Diwali episodes: fix it, rework the content strategy, and review all schedules before planning ahead.
- JR-0076 (due 2026-10-29 20:30) and JR-0078 (due 2026-10-30 20:30) held to Buffer draft on Instagram and YouTube; JR-0079 and JR-0081 scheduled into those slots on both platforms. JR-0064, JR-0076, JR-0078, JR-0080 added to held_episodes (never scheduled).
- Rule R5 (STRATEGY.md, review-rules.json, writer rules): no other-faith festivals, rituals or practices; enforced by safety.faith_framing (any hit holds for review).
- Published Diwali episodes JR-0071..JR-0075 are left up (published posts are never deleted automatically); removing them needs Selvin's explicit go.
- Weekly plans from 2026-11-02 use the Christian calendar (Global Bible Month, Thanksgiving, Advent) for at most 2 seasonal episodes a week and rotate emotions away from all-"sad".


## DEC-JR-013 — Skill library, self-calibrating review, R6 length cap, comment replies (2026-10-29)
- Why: Selvin asked for a full strategist loop using the Instagram/YouTube agent skills and the
  creator-skill list, with genuine comment replies, all saved to GitHub for reuse.
- What: vendored skill packs (MIT/Apache, licenses kept) in `skills/`; JR playbooks; `skill_review.py`
  (advisory) with `--calibrate`; R6 (95–120 spoken words) from calibration evidence; first 4 YouTube
  comment replies posted and logged.
- Not done: hook score is not a gate (it does not predict our views). Instagram comments pending
  (Meta reCAPTCHA blocked the cloud browser on 2026-10-29).

## DEC-JR-0xx — 2026-10-29 — Algorithm & timing review
- IG ranks on watch time, likes and sends, with sends the key to non-followers (Mosseri, 2026-10-23). Our data agrees: watch time r=0.40, sends/reach r=0.27, likes ~0.
- IG timing stays 08:00/20:30 (AM vs PM flat; scheduling and hashtags don't change reach). YouTube morning beats night about 2x, so EXP-003 tests 13:00 IST instead of 20:30.
- Added R7 send-worthy, R8 first frame, R9 follow reason. Bottleneck: 0 followers gained per reel.
- Full notes: content-os/research/algorithms-and-timing-2026-10-29.md

## DEC-JR-014 — 2026-10-29 — Open AI disclosure
- Viewers asked whether the videos are AI. The user chose to say yes openly and to label it.
- The honesty line in every new caption and YouTube description is now "An imagined reply with AI-made visuals. The Scripture is quoted as written." (safety.HONESTY_LINE). Older packages keep their old line so their Buffer drafts still verify.
- Comment rule: answer "is this AI?" with a plain yes (comment-replies.md). Native platform labels (YouTube "altered or synthetic content", Instagram "AI info") are set where the tools allow.
- Fits Mosseri 2026-10-23: AI content isn't throttled, but label it.
- 2026-10-29 addendum: Buffer API supports `isAiGenerated` on Instagram and YouTube post metadata, which makes the platform apply its native AI label. Every createPost/editPost path now sends `isAiGenerated: true` (content_os/client.py, daily/buffer.py, buffer_edit_due.py, publish-buffer.ts). The 21 queued Buffer posts (14 scheduled, 7 drafts) were edited to carry it. The 70 published YouTube Shorts were set to "AI use: Yes" in Studio. Published Instagram Reels can't be relabeled via API; that's done in the app.

## DEC-JR-015 — 2026-10-29 — Slots 08:00 + 19:30 IST, verse Story 08:05
- Selvin moved the evening slot from 20:30 to 19:30 IST on Instagram and YouTube, and dropped the 6-7 AM posts. The verse Story moves from 06:37 to 08:05 (daily-bible-post.yml cron 35 2 * * *).
- Buffer posting schedule on both channels is now 08:00 and 19:30 every day (Asia/Kolkata). The 8 already-scheduled 20:30 posts (Oct 29 to Nov 1) were moved to 19:30 via editPost, and episode state and the week plan were updated.
- Supersedes EXP-003 (YT 13:00). Self-evaluated under EXP-005: a bi-weekly self-review reads own-account results plus official algorithm updates and applies the experiments.json decision rule automatically.

- 2026-10-30 (Selvin): Global Bible Month 2026 runs as Stories only (no extra Reels/posts). The 08:05 verse Story uses content-os/series/global-bible-month-2026.json for Nov 1-30 (Genesis to Revelation, Day N of 30); cards are built by build-series-posts.yml into release bible-month-2026.

- 2026-10-30: JR-0077 misused Matthew 5:37 (oaths) for a lending-boundary story; IG commenter called it out. Added R10 (verse must mean it in context). Corrected draft JR-0077R uses 2 Corinthians 9:7; it stays a draft until Selvin approves replacing the live Reel.

## DEC-JR-016 — 2026-11-05 — Scripture switched from BSB to the King James Version (Selvin in chat)
- Selvin: "NIV or KJV, like original normal english". Accuracy first: "perfection is very very important, not anything against the Bible".
- NIV ruled out: Biblica caps quotation at 500 verses per platform and requires a licence for AI-made or voiced content. KJV (1769 standard text) is public domain (outside the UK Crown patent on printing), so no cap, no licence, no AI restriction.
- One setting: `config/content-os.json` `scripture_version: "KJV"`, read by `scripts/daily/scripture.py` (Python) and `scripts/get-bible-verse.ts` / build scripts (TS). `scripts/daily/bsb.py` is now only an alias for the active text.
- Text: `data/bible/kjv.json`, from eBible.org eng-kjv (downloaded 2026-11-05), 31,102 verses, same keys as `bsb.json`; supplied-word brackets, pilcrows, Strong's numbers, footnotes, Psalm titles removed. Cross-checked word for word against scrollmapper KJV and aruljohn KJV; 10 supplied "Lord" -> "LORD" corrections to match Bible Gateway / bible-api.com (listed in the file).
- Gates fail closed: validator, render gate and package QA reject anything not verbatim KJV (case-sensitive, so "Lord" for "LORD" fails) and any other translation label; `jr_daily.py to-kjv EID` converts an unpublished, not-yet-in-Buffer episode (reference unchanged).
- Converted: 365 daily promises (`scripts/bible.json`), Global Bible Month days 6-30 (days 1-5 were already posted in BSB and are kept as posted), draft JR-0077R, unpublished episodes JR-0059, JR-0064, JR-0094, JR-0095. Verse cards move to releases `bible-posts-v3-kjv` and `bible-month-2026-kjv`; `daily-bible-post.ts` refuses any release not ending in `-kjv`.
- Not changed: posts already in Buffer (JR-0089..JR-0093 scheduled, JR-0076/0078/0080 parked) keep their BSB text; nothing in Buffer was edited. Held JR-0035/JR-0036 (NIV) untouched without explicit authorization.

## DEC-JR-017 — 2026-11-05 — Hooks, family-pressure lane, share line, first comment (Selvin in chat)
Selvin (2026-11-05 17:01 IST) approved the five-point upgrade plan: "so plan completly improve it include it". Four were built. The fifth, the YouTube slot, was deferred by Selvin to the EXP-005 read. Posts already in Buffer (JR-0089..JR-0093) were not touched, and nothing was deleted.
1. **R11 no question hooks.** Data (YouTube median views by hook type): question 382 (n=41), statement 1,270 (n=11), confession 1,440 (n=24). Instagram is neutral (question 1,526, statement 1,559, confession 1,319). One script feeds both platforms, so line 1 is a confession or a statement everywhere. Built: `safety.hook_kind`, a validator failure in `pipeline.v3_script_problems` (from JR-0094, `RULES_V3_FROM`), `hook_rule` and `allowed_hook_types` in every brief, `brain.build_plan` assigns only confession/statement hook strategies to new slots, and R11 in review-rules.json.
2. **Weekly family-pressure Reel.** After JR-0060 (12.9K IG views) and JR-0071 (5.4K), both posted at 08:00. One a week, Monday 08:00 IST, through `config/content-os.json` `series_lanes` and the backlog `content-os/series/family-pressure.json`. That backlog holds the six context-checked ideas from community/ideas.md (fed5f77). The planner reserves the lane slot, and lane episodes are never used as spares for other slots. First episode: **JR-0096**, Psalm 27:10 (KJV), for Mon 2026-11-09 08:00 IST. It goes through the normal gates (validator, R6, R10, render, package QA) and the distributor under DEC-JR-005. Backlog: 11-16 1 Samuel 16:7, 11-23 Ecclesiastes 3:1, 11-30 Psalm 103:13, 12-07 Galatians 6:5, 12-14 John 9:3. No gate removed.
3. **R12 share line.** The script's last line (speaker `engagement`) is a share line in the channel voice, worded freshly each time. The validator fails a missing share line or a word-for-word repeat of the last 7, and package QA fails a caption without one. No "type amen" or bait. Why: sends drive non-follower reach (Mosseri 2026-10-23; our sends/reach r=0.27).
4. **R13 first comment.** New package field `first_comment`: one easy, warm question, checked by package QA. Path: the Buffer GraphQL `InstagramPostMetadataInput.firstComment` exists (introspected 2026-11-05), so Instagram posts get it through createPost/editPost metadata (content_os/client.py, daily/buffer.py), read back as `InstagramPostMetadata.firstComment` and recorded per post as `first_comment: SET`. `YoutubePostMetadataInput` has no such field, so the every-2-days comment run posts and pins it on YouTube (skills/jesus-replies/comment-replies.md).
5. **YouTube morning slot: deferred.** The evening slot is already 19:30 (DEC-JR-015), which is EXP-005's test arm, so there was no 20:30 slot to move. Selvin chose to keep YouTube at 19:30 until EXP-005 is read on 2026-11-12 (never change slots on n<10). A review note in experiments.json EXP-005, copied into analytics/slot-test.json on every rewrite, asks that read to weigh 05:00 IST against 19:30. Why 05:00: it is 3 h before 08:00 and 18:30 US Eastern. Data: YouTube 08:00 median 1,198 (n=24) vs the old 20:30 median 725 (n=27). Slot table unchanged.
- To meet R11-R13, the not-yet-in-Buffer JR-0094 and JR-0095 got share-line endings and first comments. JR-0095's question hook became a statement ("Jesus... good news came. I can't enjoy it."). Their verses and references are unchanged.

## DEC-JR-018 — 2026-11-05 — Five growth formats (Selvin in chat)
Selvin (2026-11-05 17:25 IST) approved the growth-formats list: "do it". Built as one change set; every new episode still goes through the validator, R6, R10-R13, render QA, package QA and the normal distributor under DEC-JR-005. Nothing already in Buffer was touched and nothing was deleted. Scripture stays verbatim KJV (DEC-JR-016) and R10 applies to every verse.
1. **Part 2 sequels.** New lane `sequels` (content-os/series/sequels.json); a backlog item may pin its own weekday/slot (`brain.lane_slots`), and a slot already taken by an earlier lane is never double-booked. First: **JR-0097**, Part 2 of JR-0060 (12,953+ IG views), same character, she finally answers the aunty; Colossians 4:6 (KJV) (Proverbs 15:1 was first choice but JR-0090 used it within 14). Statement hook, share line, first comment, caption "Part 2 / Missed Part 1?" line, YouTube description links the Part 1 Short. Slot: **Tue 2026-11-10 08:00 IST** (the next open 08:00 after Mon 11-09, which is the family-pressure slot, JR-0096; 11-05..11-08 08:00 are already in Buffer). Package QA (`daily/formats.package_problems`) requires the Part 1 pointer.
2. **"Jesus replies to your comment".** Episode `format: "comment-reply"` with `comment {text, platform, date, handle: null, show_handle: false}`; the renderer draws the comment as a card at the top for the opening exchange (`src/CommentCard.tsx`), labelled "A viewer commented on YouTube", handle hidden (config `comment_reply.show_handle: false`). The validator fails a comment not logged in content-os/community/, a crisis comment, bait, or a visible handle. Lane `comment-replies`: one a week, Thursday 19:30 IST; `ready-buffer.json lane_gaps` reports any weekly lane week without a backlog item. First: **JR-0098**, "I forgave her but I can't let her back in, and it left me hollow" (YouTube, 2026-10-29), Romans 12:18 (KJV), Thu 2026-11-12 19:30 IST. Instagram's native "reply with Reel" is not in the Buffer API, so it posts as a normal Reel/Short.
3. **Tamil and Hindi subtitle versions.** Licence: Tamil IRV (tam2017) and Hindi IRV (hin2017), © 2017-2019 Bridge Connectivity Solutions Pvt. Ltd., **CC BY-SA 4.0**, from eBible.org (copyright pages in the VPL archives, checked 2026-11-05). Tamil Union Version / Hindi OV were not used: no clear licence statement found (not listed on eBible.org). Bundled as `data/bible/ta-irv.json` and `hi-irv.json` by `scripts/subtitles/build_irv_bibles.py` with English keys; verse-count check: every one of the KJV's 31,102 keys present, extras are versification splits only (3 John 1:15; Revelation 12:18 in Hindi), no empty verses. Only change: Hindi inline cross-reference brackets removed (2,529 verses), stated in the attribution line ("cross-references omitted"); the bundled files carry CC BY-SA 4.0 (share-alike) themselves. Every subtitle post carries the bundle's `attribution_line` in caption and description (package QA). Render: `subtitles` on the episode -> `lines[].subtitle` -> `src/SubtitleTrack.tsx` (Noto Sans Tamil / Devanagari), one cue per reveal frame, placed between the dialogue line and the characters; the verse cue is the bundled IRV text verbatim (validator checks it against the bundle for the same reference), story lines are human translations. Frames checked visually (Tamil verse frame, Hindi verse frame). Opt-in flag `subtitle_versions` (default ON, one per week per language) adds lanes `subtitles-ta` (Wed 19:30) and `subtitles-hi` (Sat 19:30); turning it off removes them. Each is its own episode id with `variant_of` (originality is not checked against its own source). First: **JR-0099** Tamil of JR-0063 (Isaiah 49:15, Wed 2026-11-11 19:30) and **JR-0100** Hindi of JR-0084 (Isaiah 40:29, Sat 2026-11-14 19:30); the spoken/English verse is re-quoted in KJV. JR-0060 was skipped: Part 2 runs that week and its Psalm 37:4 reads as a marriage promise in that story (R10).
4. **Weekly YouTube compilation.** `scripts/content_os/compilation.py` + `.github/workflows/jr-weekly-compilation.yml`, Sundays 21:00 IST, first run Sun 2026-11-08. The week's published Shorts (most-viewed first, kept in publication order) fill 6-8 minutes; each vertical Short is centred on a blurred 1920x1080 fill, so the file is horizontal and YouTube treats it as long-form. Chapters start at 0:00, one per Short, titled "<title> | <ref> (<version>)". Held/pulled episodes, faith-framing hits and JR-0077 (R10 miss) are never re-published. Buffer publishes YouTube Shorts only (support.buffer.com: "We do not support long-form YouTube videos at this time"), so the video, compilation.json and description.txt are stored as release `jr-compilation-<week_start>` for a manual YouTube Studio upload; nothing is posted. Shorts published before 2026-11-05 show the BSB, so their chapter labels say (BSB) — the label always matches what is on screen; from the week of 11-09 the chapters are KJV.
5. **Weekly Instagram verse carousel.** Buffer supports it: `createPost.assets` takes an ordered list of `image` entries; the PostType enum lists `carousel` but Buffer rejects it for Instagram ("Valid types are post, story, or reel"), so a carousel is `type: post` with several images (read back 2026-11-05: 7 image/png assets). `Buffer.create_carousel` (content_os/client.py), gates in `content_os/carousel.py` (5-7 slides, cover first, share slide last, every verse verbatim KJV with an R10 note, caption share line + KJV label + 5 hashtags, first_comment R13, slot never 08:00/08:05/19:30), slides rendered by `render_carousel.ts` in the BibleVersePost card style (Stills `CarouselVerse`, `CarouselCard`, 1080x1350), hosted from the public repo at the commit that added them. The content-OS cycle schedules authored carousels (`cli.py carousel`); a post whose text is already in Buffer is adopted, never duplicated. Slot: **Saturday 12:30 IST**. First: **CAR-2026-11-07** "5 verses for when family pressure hits" (Exodus 20:12, Proverbs 15:1, Ecclesiastes 3:1, Philippians 4:6, Matthew 11:28), scheduled in Buffer for Sat 2026-11-07 12:30 IST (post 6aec74a51c4d995fa9b262ae).
- **Found while scheduling: Buffer's Instagram first comment is a paid feature** ("First comment requires a paid plan", 2026-11-05). So DEC-JR-017's R13 path through `metadata.instagram.firstComment` would have rejected every new Instagram post from JR-0094 on. New flag `config/publishing-rules.json buffer.instagram_first_comment: false`: the distributor, daily pipeline and carousel no longer send it; first_comment stays required in packages and the comment run posts it under each new Reel (and pins it on YouTube) by hand. Flip to true only after a plan upgrade (Selvin's call; money).
- Week of 2026-11-09 now has five lane slots (Mon AM family, Tue AM sequel, Wed PM Tamil, Thu PM comment reply, Sat PM Hindi); the planner fills the other nine from ready inventory or new ids from JR-0101. The carousel uses one of Instagram's 8 scheduled-post headroom (scheduled_limit unchanged).

## DEC-JR-019 — 2026-12-12 — EXP-005 read: YouTube 19:30 below 0.8x control (recommendation only)
YouTube 19:30 median 488 (n=26) vs control 611 = 0.799x, so the decision rule says revert YouTube's evening slot to 20:30. Instagram 19:30 is 0.89x (n=28): no change. The pipeline has one slot table for both platforms (publishing-rules.json slots, cli.cfg_load, brain.lane_slots), so a YouTube-only revert is not supported and was not hacked in; Buffer and the slot table are unchanged. YouTube 08:00 also fell (963 -> 812.5), so some of the dip is channel-wide. Decision for Selvin: add per-platform slots (code change) or accept both-platform 19:30 until the 2026-12-26 read. New algorithm item: Instagram unlabeled realistic AI content leaves recommendations since 2026-12-02; we always send isAiGenerated: true.
