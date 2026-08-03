# Ambassador kit: what to actually post

For campus ambassadors and creators. Everything here is ready to post. Nothing needs approval.

## Read this first, it is the whole reason the kit exists

Almost every post that fails, fails the same way, and it is never a talent problem. Creators who are
given nothing to work from improvise into the one shape that does not work: an ad. The single most
common version is **naming OpenTrade in the opening line**, which tells a viewer this is marketing
before it tells them anything worth staying for.

That is a briefing failure, not a you failure, and this kit exists to fix it.

So the rule that governs this entire kit:

> **You are not posting an ad. You are posting your own result, and OpenTrade happens to be in frame.**

`MUST-NOT.md` §3 says it directly: never end on a logo or wordmark CTA, market subtly, the last frame is
your face. A share card is the receipt for something you did, not a banner.

---

## The one post that works, and why

`share-cards/beat-the-bot.png`

**"you 5, chatgpt 3."** That is the whole post. No explanation, no link, no pitch.

It works because of what `CANON.md` §2 calls the payoff emotion: **ego, beating something supposed to be
smarter than you.** Nobody shares a study app. Everybody shares a win over the machine that is meant to
be better than them. The card is designed so the only thing a viewer can do is wonder whether they would
have beaten it too.

**Caption it like a person, not a brand:**

- `chatgpt got cooked today`
- `5 to 3. it had one job`
- `the bot is not beating me at this one`

**Never caption it:**

- `Check out OpenTrade, the app that...` (names the brand in the hook, the measured failure)
- anything with a link in the post itself (X demotes outbound links)

## The game cards, and why you should post different ones

`game-cards/` has one card per mode, each with its own colour. Post **different games on different
days**, not the same card repeatedly. The point is that people start recognising the set, and the
fastest way to kill that is to make all five look like the same ad.

| Post this | When |
|---|---|
| `game-cards/tickerdle.png` | You solved it in few guesses. Best one for "everyone got the same company today" |
| `game-cards/higher-lower.png` | A long streak. The chain breaking is the interesting part |
| `game-cards/runway.png` | A good crisis run |
| `game-cards/news.png` | You called a story before the market |
| `game-cards/arena.png` | You got in. The dark card is the flex, use it sparingly |

The Arena card is dark because the Arena is the only thing you have to earn. Posting it constantly makes
it ordinary, which defeats the whole point.

## The cards

| Card | When to post it |
|---|---|
| `share-cards/beat-the-bot.png` | Any day you beat the bot. The workhorse. Post this most |
| `share-cards/beat-the-bot-clean.png` | Same, sized for a longer run (Higher / Lower) |
| `share-cards/streak.png` | Milestone days only. Day 7, 12, 30, 50. Posting a streak every day is noise |

Regenerate any of them with your real numbers: edit the `CARDS` list at the top of
`build/build-sharecards.py`, then `python3 build/build-sharecards.py`.

### The grid never spoils the answer, and that is deliberate

The little row of squares carries the **shape** of a result, never its content. Filled means a hit, empty
means a miss, exactly like Wordle's emoji grid. It never says which ticker, which direction, or what
today's answer was.

**This matters more than it looks.** `MUST-NOT.md` §5 bans revealing today's Tickerdle answer or
Higher/Lower chain in the post, the caption, the thumbnail **or the comments**, because everyone gets the
same puzzle that day and that shared answer is the strongest organic share mechanic the product has. One
spoiler converts a thing people compare into a thing people have already seen.

The card generator has no field that can hold an answer, so the safety is structural. **Do not screenshot
your actual board instead.** If you want to show more, show the score, not the screen.

---

## Backgrounds for your own posts

Drop your own text over these. All are 2048px.

| File | Good for |
|---|---|
| `textures/ribbon-coin-yellow-on-cream.png` | The default. Two thirds empty cream above one yellow gesture, built for a headline |
| `textures/confetti-coin-yellow-on-cream.png` | Milestones. Streak hits, level cleared, a result worth celebrating |
| `textures/paper-cream-plain.png` | Neutral base. Use under anything |
| `textures/foil-gold-on-ink.png` | The only dark one. Use when your feed is all light and you need contrast |

## Objects, when you need a visual with no words

| File | Reads as |
|---|---|
| `objects/mark-embossed-gold-foil.png` | The brand at its most premium. Profile art, section openers |
| `objects/founders-tee-cream.png` | The Day 50 tee. **The only prize you may name in content** |
| `objects/arena-table-five-chairs.png` | The Arena, without saying it. Five seats, empty, waiting |
| `objects/arena-trophy-brass.png` | A win worth keeping |
| `objects/invite-wax-seal-o.png` | Invitation and selection. Fellowship, ambassador welcome, "you're in" |
| `objects/hands-phone-blank-screen.png` | A human beat with no fake UI. The screen is deliberately blank |

---

## The hard rules, short version

Full list is `strategy/MUST-NOT.md`. These are the ones ambassadors break most.

1. **Never name OpenTrade in your first line.** It is the single most common failure in the audit.
2. **Never post today's answer**, in the image, the caption, or a reply.
3. **No gambling words.** No bet, wager, odds, all-in, parlay. It is a game, say game.
4. **No day-trading framing.** Not "trade every day", not "time the market".
5. **It is paper only.** Never imply real money is at stake, never tease that it unlocks.
6. **Never say course, study tool, financial literacy, education app, or homework.** Say game, streak,
   rep, sharper, your read, beat the bot.
7. **No em dashes.**
8. **Do not copy another ambassador's caption.** Duplicate hooks across accounts read as coordination to
   the platforms, and coordinated posting gets accounts limited.
9. **Link `opentrade.live`**, and only in a reply or your bio, never in the post itself. The old
   `opentrade.live` now redirects to a retired screen, so do not use it.

## The five-second check before you post

1. Would you post this if you did not know OpenTrade?
2. Is your first line about you, not the product?
3. Does the image show a result rather than an advertisement?
4. Did you avoid the answer entirely?
5. Would a friend screenshot it?

Any no, do not post it.
