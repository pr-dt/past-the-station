# Past the Station

One true sentence a day, for when someone finds out about your streak and says "Go on, say something!"

**Try it:** https://pr-dt.github.io/past-the-station/

**Read the product spec:** [PRD.md](PRD.md)

*Unofficial concept by a Duolingo user. Not affiliated with or endorsed by Duolingo.*

## The problem

I have a 1,227-day streak on Duolingo. When people find out, they ask me to say something in Japanese. I can say 駅はどこですか, "Where is the station?" I'm never looking for a station.

I know plenty of sentences. None of them are about me, or about where I am.

## The idea

1. **Learn a pattern.** The lesson works as it does today.
2. **Make it true.** The last question asks what's true for you right now. You change one word: "Where is my charger?"
3. **Get asked when you don't expect it.** Days later, the app says "Say something!" with no hints.

## Does it distract from the core product?

It shouldn't, because it isn't a new place to go. It uses questions the lesson already has.

- **Same length:** it replaces the last question and doesn't add one
- **At most one a day:** either you make a sentence or you get asked for one
- **Skippable:** the lesson and the streak still count
- **No new tab, streak, points or notifications**

If fewer people finish their lessons, it has failed, even if they speak better.

## Product decisions

| Decision | Why | What I gave up |
|---|---|---|
| Start with a pattern you already know | The gap is using it, not learning more | New vocabulary |
| Ask what's true, not "pick a topic" | "At a café" is another textbook. "My charger" is my life | A tidy list of situations |
| Ask again later without hints | Reading a sentence isn't the same as finding it when you need it | An easy win every time |
| You can always skip it | People already feel silly in this moment | Some people will never try |

**What I cut:** topic menus, scores, and full AI conversation, which Duolingo already sells.

## What happens when the sentence is wrong?

This is the biggest open question. In the demo you only swap in words I've checked, so the sentence is always right. With your own words, the app would need to check it, show one natural version and save that one. If it can't tell, it should say so and not mark it correct.

## What I know, and what I don't

- **I know:** this keeps happening to me.
- **I found:** there's a popular meme about people with 1,000-day streaks being asked to say a sentence, so I'm not alone.
- **I don't know:** whether changing one word grows into making whole sentences. It's a first step, not a conversation.

## How I'd test it

- **Before:** ask everyone to "say something" without hints, to get a starting point
- **Groups:** half of people with 30+ day streaks get this as their last question, half get today's lesson
- **Success:** four weeks later, the share who can say a correct sentence they haven't practised, using a pattern they were taught. Whoever marks it doesn't know which group they're in
- **Guardrail:** lessons finished. A harder last question could make people quit
- **I'd drop it if:** people only repeat saved sentences and never make new ones

## Limits

- One pattern and four words, with three days squeezed into a minute. A real version needs your own words, and a check that the sentence is right
- Speech recognition works best in Chrome, which may send audio to its own speech service

## How I got here

The problem is mine: it happens every time someone hears about my streak. I turned down several other ideas before this one, pushed for it to stay inside the normal lesson, and cut the demo from a full week to one lesson and one dinner because it was too long.
