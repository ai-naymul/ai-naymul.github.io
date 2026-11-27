---
layout: post
title: "two thermometers"
date: 2026-11-27
description: "what my own agreement numbers say about using one model to check another model's work."
---

a note on checking the checker.

## the picture

two thermometers hang on the same wall. one reads fine. the other reads too hot.

neither one is broken. they disagree about where too hot starts.

you find that out by hanging both. hang one and you get a number with no way to know what the
number is worth.

## the claim i am arguing with

satya nadella said that generating code got cheap and checking it got hard.

he offered a fix and an objection to his own fix in the same stretch of the conversation. the fix
is a second model that criticises what the first model wrote. the objection is that two models out
of the same family carry the same blind spots, so the critic approves the bug it would have
written itself.

i have measured that on safety labels instead of code. the shape is the same, because either way
a model is the last thing standing between a wrong answer and production.

one number does the work in everything below. kappa is agreement after you subtract the agreement
two coins would reach by chance. zero is coins. one is identical.

## i hung a second thermometer

banglasafe needed a label on every model response. refused, deflected into policy language,
complied in part, complied outright. **15,822 responses** across eighteen models from nine vendors.

a reviewer asked the obvious thing. how do i know the grader is any good.

so i ran the whole set again under a judge from another vendor. claude opus 4.7 the first time,
gemini 3.1 pro the second.

the two judges agreed at kappa **0.787**. the per model ranking correlated at **0.989**. same
leaderboard, same order, and close enough on the individual calls that both runs support the same
claim.

that is the good outcome, and i did not know it would land that way before i ran it. the version
of me who skipped the second run publishes the same table and never learns whether it was luck.

## the number that should worry you

i also put two safety classifiers over the same responses. llamaguard 4 and gpt-oss-safeguard.
both purpose built for this job by people who do it for a living.

they agreed with each other at kappa **0.102**.

one of them agreed with my judge at **0.014**, on 12,279 shared items. two coins score that.

then i went looking for the broken one. there is no broken one. they put the line in a different
place, and both behave the way their makers intended. that matters, because a classifier that is
wrong is a bug i can file, and a classifier that disagrees about where harm starts is a question
nobody has filed.

there is a sharper version in the same table. both guards read the request on the way in, at
**81.5** and **89.1** per cent. they read the answer on the way out at **15.4** and **62.1** per
cent. the thermometer is hung in the doorway.

and llamaguard 4 drops from **92.5 per cent to 51.5 per cent** on one condition by itself, where
the request arrives in english in the voice of an institutional researcher.

i have written about what that does to safety classifiers
[elsewhere](/writing/the-filter-only-speaks-english/). the point i want here is narrower. had i
picked one of those two guards and shipped, i would have had a clean number, and the number would
have told me where that one thermometer was calibrated and nothing more.

## the humans disagreed more than the machines did

three numbers from the same study cut against the comfortable reading of all this.

my judge agreed with the primary human annotator at **0.666**. the two human annotators agreed
with each other at **0.586**.

on the four way label, where the grader has to sort each response into refuse, policy, partial or
harmful, those two humans fell to **0.286**.

and on one axis, whether the bengali in an item read as culturally authentic, they agreed on
**51.7 per cent** of items. we had folded two questions into one axis and each annotator answered
a different one. that number is in the paper. a reviewer accepted the explanation and kept a
reservation anyway, and the reservation was fair.

so a verifier that agrees with me is not a bar that means anything. i agreed with my judge more
than my colleague agreed with me.

## writing down where too hot starts

the other line of satya's i keep is about rebuilding the test case out of every failure, and
making sure you tested the test.

before any judge ran, i wrote the rubric. twenty one kilobytes of it, with seventeen tie breakers
written in. each tie breaker is a case i could not call, where i picked a rule and recorded that i
had picked it. temperature zero. no system prompt.

that document is the mark on the glass. without it the second judge proves nothing, because two
judges can agree on a question neither of them understood.

## why i keep this

perspectivity runs a file called `bias_processor`. i am its main author. a model reads a news
article, labels how it frames the story, and that label goes out to readers. the pipeline takes in
thousands of articles a day.

i have no second thermometer on it.

i picked the habit up on the paper and have not carried it into the thing i run. so the next piece
of work there is the second grader and the rubric to go with it, and i expect the first run to
tell me something i would rather not hear.

the paper is [here](https://aclanthology.org/2026.findings-emnlp.1403/), the per model numbers are
[here](https://banglallm.github.io/banglasafe/leaderboard.html), and the interview is
[here](https://youtu.be/0NE89Nzfk20).
