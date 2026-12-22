# Writing a Racket Stories post

This is the house guide for new posts. The scheduled writer follows it every Thursday, and so should anyone adding a post by hand.

## Who writes

New posts come from a **coach or a club/group chair**, in one of three moods. Rotate so the same voice doesn't appear twice in a row. Check the newest posts in `content/posts/` and the open post PRs first, because several drafts are usually waiting.

| Author key | Who | Mood | Voice |
|---|---|---|---|
| `terry` | Coach Terry, 22 years coaching tennis, reluctant padel coach | **Moaning** | Grumbles, repeats the gripe, "in my day", short angry sentences, grudging admissions at the end |
| `mel` | Coach Mel!, tennis + pickleball coach, runs the Saturday pickleball drop-in | **Enthusiastic** | CAPITALS, double exclamation marks, tangents, loves beginners, winds Terry up |
| `malcolm` | Malcolm, club chair, ex-treasurer | **Dry** | Deadpan, very short paragraphs, minutes-style asides, understatement, the occasional numbered list that goes nowhere |

The older players (Bev, Dan, Priya, Graham) and Jake can turn up in comments, and now and then as a guest author, but new posts should normally be a coach or chair.

## What to write about

Pick **one** small, specific gripe, joy or observation about **tennis, pickleball or padel** (squash and badminton now and then), seen from the coach's or chair's side. Then keep coming back to it. Ideas:

- pickleball lines painted on tennis courts; the noise; the "dink"
- padel courts booked solid while tennis courts sit empty, or the reverse
- the parent who coaches from the fence
- juniors who only want to hit serves
- the AGM item about court allocation, again
- running a beginners' course when nobody turns up, or 30 do
- rain, floodlights, leaves, the roller nobody can find
- the ball machine, the ball basket, the ball budget
- someone's new £300 racket
- the WhatsApp group, the booking system, the waiting list
- people who won't change partners at a social

**Positions the blog takes.**

- **Padel posts are pro padel.** The post itself takes padel's side: it brings new and younger people into clubs, it's easy to start, it's good for a club. The **comments push back** from the tennis side: padel is mostly busy only in the evenings while tennis is played all day and all evening, it's noisy, and no tennis court should be dug up for it. Never argue in a post for converting or removing tennis courts. Jake's view is that the two should co-exist.
- Over-subscription is a nice problem: the answer is fitting everyone in (rotations, sit-outs, more sessions), never capping numbers.

Don't repeat a topic already on the blog. Skim the titles in `content/posts/` and in the open post PRs before choosing.

## How it should read

- **Unpolished.** It reads like a real person typed it in one go. No neat structure, no "Step 1, Step 2", no tidy conclusion. At most one or two headings, usually none.
- **One point, hammered.** Say it at the start, wander off, come back to it, say it again at the end.
- **Write for a stranger at another club.** The reader is someone who has never been to our club. They should recognise their own club in it and think "that's us", not feel they've walked into someone else's committee meeting. No notices to members, no "for those who weren't there", and no jokes that only work if you know the regulars. Talk about what happens at clubs ("every club I've been at…", "if you've ever run a…").
- **Specific and petty.** Times, numbers, prices, weather, the biscuit tin. A made-up first name now and then is fine, but don't build a cast list of club members the reader is expected to know.
- **Change the shape every time.** Read the last two or three posts first and don't reuse their structure: minutes, numbered lists, one-line paragraphs, a sign-off, a P.S. The mood (moaning, enthusiastic, dry) is a tone, not a template. Malcolm can be dry in one long ramble. Terry can moan in a list. Mel can be excited in a letter.
- British English. 300 to 600 words. Contractions. Some fragments. Some CAPITALS for Mel. A **P.S.** now and then, not every time.
- No em dashes. No "delve", "navigate", "landscape", "game-changer", "in today's world" or "it's worth noting". No moral-of-the-story ending.
- **Rallio:** only mention it when it naturally fits, at most once, in passing, linked to the most relevant page (`https://rallio.io/mixers/`, `/ladders/`, `/box-leagues/`, `/for-clubs/`, `/for-groups/`, `/for-coaches/`, `/features/`, `/padel/`, `/pickleball/`, `/tennis/`). Plenty of posts shouldn't mention it at all.
- Never name real clubs, real coaches or real people (except Jake).

## Getting found in search

The `title` is the author's voice and stays on the page. Nobody searches for "46 sorries", though, so every post also gets a `seoTitle`, which is only used in the browser tab and in Google's results.

- Before writing, decide the **one plain question or phrase** a stranger at another club would type that this post answers: "how to run a tennis ladder", "padel court size", "pickleball lines on tennis courts", "how to run a social tennis mixer". Write the post about the gripe as usual, but make sure that topic is actually in it.
- `seoTitle`: that phrase first, then a hint of the story. 43 characters at most, because the site adds " | Racket Stories" and Google shows about 60. Sentence case, and different from every other post's and label's. Example: `Tennis box leagues: why nobody plays early`.
- `description`: 160 characters at most. The build stops if a title or description is too long.
- `description`: say the topic in the same plain words in the first sentence, then the story.
- Use the plain words for the topic at least once in the first two paragraphs, as the author would say them ("our box league", "the padel courts"), not only a nickname for it.
- If the post contains a useful fact (court sizes, how byes work, ladder rules), say it plainly in the post. Those are the bits people search for.

## The file

Create `content/posts/<short-hyphenated-slug>.md`:

```markdown
---
title: A short title the author would actually write
seoTitle: The topic in the words someone would search   # goes in the browser tab and Google only
date: YYYY-MM-DDTHH:MM        # today's date, an evening time, UK local (reset on publishing)
author: terry                 # terry, mel or malcolm
labels: Pickleball, Coaching, Club life
description: One or two plain sentences for Google and link previews (no hype). Name the topic in plain words.
image: night-courts           # one of the names in static/images (without -400/-800)
imageAlt: What the image shows
---

Opening paragraph or two (these show on the home page).

![Alt text](night-courts "A grumpy or excited caption in the author's voice")

<!--more-->

The rest.
```

- Labels: reuse existing ones where they fit (`Tennis`, `Padel`, `Pickleball`, `Squash`, `Coaching`, `Club life`, `Rants`, `Beginners`, `Mixers`, `Ladders`, `Box leagues`, `Organising`, `Levels`, `Finding a game`, `Juniors`, `Committee`). Two to four labels. A brand new label also needs an entry in `content/labels.json` (a `seoTitle` of 43 characters at most, a `description` of 160 characters at most, and a two or three sentence `intro` for its label page), or the build stops.
- Images available: `clay-court`, `just-friendly`, `level-up`, `night-courts`, `noticeboard`, `organiser-cartoon`, `organiser-desk`, `racket-wall`, `saturday-cartoon`. Pick the least recently used one that fits.
- Markdown parser quirks: a paragraph starting with `1.` becomes a list; don't start a line with a number and a full stop unless you want a list. Don't put straight double quotes inside the image caption.

## Comments

Add 2 to 4 comments for the post in a new file, `content/comments/<slug>.json` (a JSON array, same slug as the post file, or the build stops). Never edit another post's comments file. Commenters can be made-up first names, `Anonymous`, or the regular authors (`{"author": "bev", ...}`). They should bicker, agree or go off topic like real blog comments. Mix in readers from other clubs ("Sarah, club captain", "Anonymous"), so it doesn't read like the same six people talking to each other. Comment times must be after the post time.

The comments are where Rallio fits best. Most posts should have **one** comment that mentions it naturally, linked to the page that matches the problem in the post (`/mixers/`, `/ladders/`, `/box-leagues/`, `/for-coaches/`, `/for-clubs/`, `/for-groups/`, `/pickleball/`, `/padel/` or `/tennis/`). Usually that's Jake replying with a practical tip, or a reader saying what their club uses. It should answer the gripe in the post, not sell. One Rallio comment per post at most, and the other comments carry on bickering. Markdown links work in comments: `[Rallio](https://rallio.io/mixers/)`.

```json
[
  { "name": "Sue W", "date": "2026-10-17T21:40", "text": "..." },
  { "author": "terry", "date": "2026-10-18T07:02", "text": "..." }
]
```

## Before opening the PR

1. `npm run build` must succeed. It builds the site and runs `scripts/security-check.mjs`, which checks that every internal link resolves and that nothing unsafe got in (raw `<script>`, `javascript:` links, external images or embeds).
2. Don't put raw HTML in a post. Plain markdown only.
3. Re-read the post out loud in your head. If it sounds like an article, rough it up.
4. Commit on a branch called `claude/post-YYYY-MM-DD` and open a **draft PR** against `master`. The title is the post title and the body has a 2-line summary (author, mood, topic). Never merge it until Jake says to. The steps for publishing are in the README, under "Publishing a story".
