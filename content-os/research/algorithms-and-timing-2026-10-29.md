# Algorithms & timing review — 2026-10-29

## What the platforms say (sources, fetched 2026-10-29)
**Instagram Reels** (Adam Mosseri, quoted in zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach, 2026-10-28):
- Top signals: watch time, likes, sends. Likes weigh slightly more with followers, **sends weigh more for non-followers**.
- 2026-10-23: Instagram focuses "a lot more" on posts people send to a friend than on comments. Comment-bait is not the lever.
- Track: sends per reach, likes per reach, average watch time.
- More and more reach comes from recommendations to non-followers. Originality, recency, and a chance for every post ("breakouts") are also ranked.
- Does NOT change reach: scheduling ("I schedule posts all the time"), hashtags (search only), ads, engaging before posting.
- AI content is not throttled but should be labelled. **AI dubbing (12+ languages, opt-in, own voice)** is a reach lever for spoken reels.
- Trial Reels (non-followers first) are fine for testing; re-trialling the same reel is not.
- Users can pick topics in "Your Algorithm": a tight niche is easier to match.

**YouTube Shorts** (YouTube Help + Studio definitions as summarised by clyper.io, tubeanalytics.net, prepublish.ai, 2026):
- Gate signal: "How many chose to view" (viewed vs swiped away) in the first seconds, then average % viewed and average view duration, then likes and surveys.
- Since 2026-08-24 a view counts from frame one; **engaged views** exclude quick swipes and loops.
- The Shorts feed is personalised and tunes for recency; it is separate from long-form.
- Since Oct 2026: channels that mostly re-upload others' videos get less Shorts reach. Ours is original, so we're fine.

## What our own data says (publications.json, as of 2026-10-29 11:11 IST)
Instagram (n=41 reels with reach > 200):
- Median: 1,238 reach, 11.1 s avg watch, 0.48% sends/reach (shares/reach), 7.9% likes/reach, 1.1% saves/reach.
- Correlation with log views: **avg watch time r=0.40**, sends/reach r=0.27, saves/reach r=0.23, likes/reach r=-0.06. This matches Mosseri's ranking.
- Followers gained = 0 on every reel that reports it (n=35). **Reels reach strangers but don't convert them.** That is the growth bottleneck.
- Comments median 0.
- Slot: AM 1,284 vs PM 1,358 (weeks 41-43, n=20 each). No real difference.

YouTube (n=64):
- Slot: **AM 1,139 vs PM 611** (weeks 41-43, n=20 each). Morning wins about 2x, consistent with EXP-002.
- Weekday medians on n=6 per day are noise. Do not act on them.

## Decisions
1. Timing is secondary on IG (Mosseri plus our flat AM/PM). Keep 08:00 + 20:30 IST on Instagram.
2. YouTube: move the evening Short into the morning/midday band. Test 13:00 IST against 20:30 for 14 days (EXP-003), keeping 08:00.
3. New review rules R7 (send-worthy), R8 (first frame), R9 (follow reason). See review-rules.json.
4. Turn on Instagram AI dubbing (Hindi/Spanish/Portuguese where offered) as EXP-004. The user has to enable it in the app because it is opt-in.
5. Track sends/reach and watch time as the IG north-star metrics. Views and comments come second.

## Review 2026-11-12 (official changes since 2026-10-29)
**Instagram**
- 2026-10-21 Meta Q3 call (Susan Li, via smmtoolbox.com/meta-q3-reels-sequence-ranking, fetched 2026-11-12): Reels are now ranked in sequences, not one at a time; **nearly 45% of recommended Reels are under 1 day old** (+11 pts vs Q2). A Reel's first 24 h matter more than ever. Supports posting when our viewers are awake; no new "best time" rule.
- 2026-10-28 to 11-03 Mosseri with Colin & Samir (uppbeat.io/blog/creator-news/whats-working-on-instagram-right-now-carousels-and-sends-says-adam-mosseri, fetched 2026-11-12): **sends per reach** is the key metric for reaching non-followers and is coming to Insights (already in Edits). **Carousels with music now show in the Reels viewer** and can resurface on slide 2. Watch time weighed less than on rival apps. Original creators get more reach. Accounts built around an AI-generated *person* must label themselves (AI-generated profile label, creators.instagram.com/blog/ai-generated-profile-label, 2026-08-31); AI tools in the creative process don't need it. Consistent with R7/R12; no rule contradicted.
- Linked Reels in a series ended 2026-10-28 (metricool.com/instagram-news). Our series continuity relies on captions, not linked Reels, so no change.

**YouTube Shorts**
- No new Shorts ranking change since the 2026-10-01 originality update (we are original). View counting from frame one (2026-08-24) unchanged; recommendations use engaged views.
- 2026-11-03 Data API: `thumbnails.set` now supports **custom thumbnails for Shorts** (developers.google.com/youtube/v3/revision_history). Possible small lever for Shorts shelf/search; not a ranking change.

**Rules:** R1-R15 unchanged; nothing official contradicts them.

**Timing (EXP-005 interim, n<10):** IG 19:30 1,466 (n=8) = 1.08x the 20:30 control; IG 08:00 1,804.5 (n=8). YT 19:30 1,463 (n=7) = 2.39x control and above YT 08:00 1,260 (n=8). Keep 08:00 + 19:30 on both. No 13:00 test; the 05:00 YouTube idea is not supported. Next read 2026-11-26.

## Review 2026-11-26
- 2026-11-17 Instagram "content protection" expanded to detect unauthorized reposts and AI-modified copies of original Reels (https://techcrunch.com/2026/11/17/instagrams-new-tool-for-creators-targets-unauthorized-reposts-and-ai-modified-videos/). Helps original channels; no rule change.
- 2026-11-17 Meta India recommendation guideline update (https://about.fb.com/news/2026/11/an-update-on-the-content-we-recommend-on-instagram-in-india). Detection tightening only; no rule change.
- 2026-11-18 Instagram hashtag search API top_media changes from 2027-02-16 (https://developers.facebook.com/documentation/instagram-platform/changelog). Not relevant to ranking.
- 2026-11-13 YouTube Studio: Research tab and revamped Insights (https://support.google.com/youtube/blog/476500653). Idea tool only.
- No official change contradicts R1-R15.

## Review 2026-12-12
- 2026-12-02 Instagram/Facebook: photorealistic AI images now need an AI label; unlabeled realistic AI content is ineligible for recommendations until labeled; Instagram/Edits show an AI notice before publish (https://creators.instagram.com/blog/evolving-our-approach-to-labeling-ai-generated-content, via https://eksis.io/blog/social-media-updates-december-2026). We keep isAiGenerated: true on every Buffer post, so no action; never drop it.
- 2026-11-23 YouTube: custom Shorts thumbnails for every creator (verified account) (https://www.tubefilter.com/2026/11/25/youtube-shorts-thumbnails-all-creators/). Not ranking.
- 2026-12-09 Instagram ReelTalk series and YouTube Insider rename: no ranking change. Meta Q3 sequence ranking and freshness items already logged.
- YouTube: no new Shorts ranking change; counting from frame one (engaged views) unchanged.
- Rules: R1-R15 unchanged; nothing official contradicts them.
- Timing (EXP-005, n>=10): IG 08:00 1249 (n=26), 19:30 1214 (n=28, 0.89x control). YT 08:00 812.5 (n=26), 19:30 488 (n=26, 0.799x control) -> revert rule triggers for YouTube only; per-platform slots unsupported, recommendation recorded. Next read 2026-12-26.

## Review 2026-12-26
- 2026-12-02 Instagram unlabeled realistic AI content ineligible for recommendations (already logged 12-12); label itself not penalized. We keep isAiGenerated: true. https://creators.instagram.com/blog/evolving-our-approach-to-labeling-ai-generated-content
- 2026-12-04 YouTube prioritizes human-made music and limits low-quality AI tracks in recommendations; not relevant to our Shorts ranking (via https://reachbrief.com/articles/instagram-can-hide-all-ai-content-without-a-label-from-recommendations).
- Creators report a Shorts traffic drop since 5-8 Dec with no YouTube confirmation (https://support.google.com/youtube/thread/481552014, via https://monalradar.com/blog/youtube-algorithm-changes). Unconfirmed, but matches our channel-wide YT dip (08:00 also fell), so the YT 19:30 reading is partly confounded.
- No new official ranking change; R1-R15 unchanged.
- Timing (EXP-005): IG 08:00 1224 (n=23), 19:30 1210 (n=24, 0.89x); YT 08:00 812.5 (n=26), 19:30 488 (n=26, 0.799x). Same as 12-12. Next read 2027-01-09.
