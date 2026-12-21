# Task <id>: <branch question>

**Role:** <role> (instructions: `<ROOT>/agents/<role>.md`)
**Case:** `<path to the case folder>`
**Your folder:** `<case>/workers/<id>-<slug>/`. Write only here.

## Question

<The one question this worker answers.>

## Hypothesis to test

<What the main agent currently believes, so you can try to break it.>

## Kill evidence

<What you would expect to find if the hypothesis is wrong. Look for this first.>

## Where to look

- `<paths, URLs, commands, search terms>`

## Method notes

<The part of the playbook that applies to this branch, pasted or summarized.>

## Limits

<Tool budget, time, whether the web is allowed, files you may change (builder only).>

## Deliver

Write `FINDINGS.md` in your folder (or `CHANGES.md` for a builder) using its template in
`<ROOT>/templates/`. Then reply with three lines only: verdict, confidence, one-sentence answer.
