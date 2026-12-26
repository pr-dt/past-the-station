# PRD: Past the Station

**Status:** concept, not a Duolingo document · **Author:** Priya Dutta · **Date:** December 2026

## 1. Summary

End one lesson a day with a sentence that's true for the learner. Days later, ask them to say something without hints.

## 2. Problem

Learners with long streaks know many sentences but freeze when someone asks them to say something. The sentences they know aren't about their own lives.

**Evidence so far:** my own experience, and a popular meme about the same moment. This needs proper user research before anyone builds it.

## 3. Who it's for

**First:** people with a 30+ day streak who can use basic patterns but rarely make their own sentences.

**Not yet:** complete beginners, who don't have enough patterns, and advanced learners, who need real conversation.

> When someone asks me to say something, I want a sentence that's true right now, so I can show I've learnt more than a phrasebook.

## 4. Goals and non-goals

**Goals**
1. Learners can make a correct sentence they haven't practised, using a pattern they were taught
2. Lesson completion stays where it is

**Non-goals**
- Full conversation
- Pronunciation scoring
- Teaching new grammar
- A new tab, streak or notification

## 5. How it works

1. **Make it true.** The last question takes a pattern from today's lesson and asks what's true for you: "What are you really looking for?"
2. **Say it.** You say it aloud, or save it if you can't talk.
3. **Get asked later.** About three days later, the last question is "Say something!" with no hints.
4. **See what happened.** You used your own sentence, made a new one, fell back on the textbook one, or froze. None of these affects your streak.

## 6. Requirements

| Priority | Requirement | In the demo? |
|---|---|---|
| P0 | Replaces the last question, so the lesson isn't longer | Yes |
| P0 | At most one a day, either making or recalling a sentence | Shown as a flow |
| P0 | Can be skipped without losing the lesson or streak | Partly: you can save without speaking, or say you froze |
| P0 | Works without a microphone | Yes |
| P0 | Checks the sentence before saving it. If unsure, says so and doesn't mark it correct | No, uses checked words only |
| P0 | Asks again later without hints | Yes, with a pretend three days |
| P1 | Accepts the learner's own words | No |
| P1 | Notices a new sentence and says so | Yes |
| P1 | A list of the learner's true sentences | Yes |
| P2 | Harder prompts over time: change a word, change the verb, then answer a question | No |

## 7. When things go wrong

| Situation | What happens |
|---|---|
| The sentence is wrong | Show one natural version and save that one |
| The app misheard | Show what it heard and offer another try, with no penalty |
| The learner can't talk | Save it, and ask on another day |
| The learner types something offensive or private | Don't save it, and never show sentences to others by default |
| The learner always skips | After three skips in a row, stop asking for two weeks |

## 8. Metrics

- **Success:** share of learners who can say a correct, unpractised sentence without hints after four weeks, compared with a control group
- **Early sign:** share of "Say something!" prompts answered with something other than the textbook sentence
- **Guardrails:** lessons finished, streaks kept, and how often people skip the last question

Targets should be set after measuring where learners start.

## 9. Rollout

1. **Research:** watch 8 to 10 long-streak learners being asked to say something. Do they freeze for the reason I think they do?
2. **Small test:** one language and a few patterns, with checked word lists and no AI
3. **Controlled experiment:** half get it, half get today's lesson, for four weeks
4. **Decide:** expand, change or stop

**Stop if** fewer people finish lessons, or people only repeat saved sentences.

## 10. Risks

| Risk | What I'd do |
|---|---|
| A harder last question makes people quit | Offer it once a day, make it skippable, and watch lesson completion |
| Swapping a word doesn't lead to real speaking | Test with unpractised sentences, not saved ones |
| Wrong sentences get marked correct | Start with checked words before opening it to anything |
| Speech recognition fails for some accents | Always allow another way to answer |

## 11. Alternatives I considered

| Idea | Why I didn't choose it |
|---|---|
| One free AI call a week | Might replace what people pay for, and AI conversation already exists in the paid plan |
| A trip mode with a countdown | Trips are rare, and others have already made similar concepts |
| A list of sentences you skipped saying aloud | Fixes missed practice, but not freezing when someone asks |
| Ordering in the language at restaurants | Duolingo has already tried versions of this, and it depends on where you live |
| Choosing a topic, such as "at a café" | Leads back to textbook sentences |

I chose this one because it starts from a moment that keeps happening to me, and it fits inside a lesson people already do.

## 12. Open questions

1. Is three days the right gap before asking again?
2. How accurate must the sentence check be before people can use their own words?
3. Does this work for languages where changing a word also changes the grammar around it?
4. Should paid AI conversation use the learner's true sentences as a starting point?
