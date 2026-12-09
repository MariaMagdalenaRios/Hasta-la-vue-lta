# AI i flödet

*Skrivs i M11. Här står vad ni har kopplat in, hur ofta det har rätt och vilka regler ni har för det. Underlaget är era egna PR:ar, inte labbens. Ni ska kunna säga när ni litar på kommentaren och när ni inte gör det – med exempel.*

## Vad vi kopplade in

We integrated an AI review workflow into GitHub Actions that runs when a pull request is opened or updated in our repository. It reviews code changes in `client/src` and `api/src`, excluding generated types in `client/src/gql`, and posts review suggestions as a pull request comment without approving or merging the PR.

The first PRs (#204, #205, #207) contained no changes in the reviewed code folders, so the review was skipped and nothing was sent. The first real reviews ran on #206. The `Tokens:` line in the job log gives:

| Run | Diff | Tokens in / out | Approx. cost |
|---|---|---|---|
| #206, first review | 123 lines | 2,117 / 1,022 | about $0.03 |
| #206, second review | 123 lines | 2,116 / 752 | about $0.02 |
| #209 | 52 lines | 1,278 / 145 | about $0.01 |

Cost is calculated from the prices in `scripts/lib/claude.mjs` ($4 per million tokens in, $20 per million out). A review of a small PR costs a few cents and takes under a minute.

## Vad vi skickar, och till vem


We send data to the Anthropic API using the configured model `claude-opus-5-5` through the Anthropic SDK.

- `ai:review` sends the code diff, limited to the first 60,000 characters.
- `ai:test` sends the selected source file, its path, and an optional specification.
- `ai:fel` sends the error log, limited to the last 60,000 characters.

Each request also includes a system prompt. The entire repository and database are not automatically sent. The API key is read from the `ANTHROPIC_API_KEY` environment variable. The scripts do not automatically remove sensitive information from the submitted content.

According to Anthropic's commercial API documentation, inputs and outputs are normally deleted within 30 days. Exceptions include legal requirements, usage policy violations, and special agreements.

API data is not used for model training by default. Exceptions include explicit feedback or opting in to model training.

Sources (accessed 2026-12-06):

- [Anthropic – Data retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)
- [Anthropic – Model training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)

## Utvärderingen

Points from the AI comments on our own PRs. Only #206 and #209 had code in the reviewed folders.

| PR | Punkten i några ord | Träff / miss / oavgjord | Varför | Vad vi gjorde |
|---|---|---|---|---|
| #206 | `.muted` text (`#777` on white) has a contrast ratio of about 4.48:1, below WCAG AA's 4.5:1 | Träff | The ratio is correct and the diff showed the colour and font size. It is an easy thing to miss by eye | Changed to `#767676` (`110a2eb`) |
| #209 | "Inget att anmärka på" for the same colour change in four views | Träff | The change is only four colour values. The comment is correct, but it did not check the other views that use `#777` | Nothing. We have not checked whether other `#777` colours remain outside the diff |
| #206 | Said nothing about the missing test, or that the x axis is the measurement index and not distance | Miss | The model only sees the diff. It cannot know that the PR checklist has "Tests added" unchecked, or how uneven the log points are. It also reports only things it is sure of, so it stays quiet on design questions | A human reviewer raised both points |

### Our own remarks first

The baseline is in [#208 "M11: före"](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/208). We wrote remarks from the diff for #206 and #207. Nobody wrote remarks for #204 and #205 before the AI comment, so those two have no baseline.

- **#206:** three remarks: the x axis is the measurement index and not distance, there are no axis values, and there is no test. The AI comment on #206 had been posted about 1.5 hours earlier (12:37 UTC, our remarks 14:04 UTC), but the author says they had not read it.
- **#207:** three remarks: mixed Swedish and English, token cost can now be filled in, and the Prestanda budget is tight. The AI comment on #207 was only "skipped", so there was nothing to read.
- The remarks were drafted with Claude Code from the diff, not written by hand.

Comparison: the AI found the contrast problem and we did not. We found the missing test and the x axis and the AI did not. The two did not overlap, which is the best argument for keeping both.

### Cost, fallback and text-only PRs

- **Fallback model:** none answered. The `Tokens:` line in the three real runs shows `claude-opus-5-5`, and the job log has no `Reservmodell` line.
- **PRs that only change text:** the review is skipped. Nothing is sent to Anthropic, so it costs nothing, and the job takes about 10 seconds. On a text-only PR the AI review is not worth anything, but it is not worth turning off either.

## Våra regler

1. The author reads the AI comment before asking a teammate for review, and fixes or answers every point.
2. If we disagree, we reply on the comment with the reason. We do not just ignore it.
3. The comment is a suggestion. The job is never a required check and never blocks a merge.
4. A human reviewer still reads the whole diff. The AI comment does not replace their approval.
5. The model never decides whether a PR is merged, and never judges security or access rules alone. A human checks those.

## Den genererade komponenten

*En Vue-komponent i ert Utpost som en språkmodell skrev först och ni sedan gjorde till er egen.*

| | |
|---|---|
| Prompten | See [the prompt](#the-prompt) below, including the files the model was shown. |
| Commiten med den genererade koden, orörd | [`a78fbad`](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/commit/a78fbadf80d003bec28c86cf770281d52572343e) |
| PR:en med anpassningarna | [#206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206) |
| Det vi ändrade, och varför (tre saker räcker) | 1. **States:** a single elevation measurement is drawn as a dot, because a one-point `polyline` draws no line (`a4944bc`).<br>2. **Keyboard / screen reader:** the chart's `aria-label` now gives the number of measurements and the lowest and highest elevation, not only "Turens höjdprofil" (`6227f8d`).<br>3. **Form:** formatted with Prettier like the rest of the client (`0044007`).<br>Also: the summary text colour went from `#777` to `#767676` to meet WCAG AA, after a comment from the AI review (`110a2eb`). |
| Det modellen gissade som inte stämde med vårt repo | We found no wrong field names or types: it used `TourLog.elevation_m` and handled `null`. It did not follow our Prettier formatting. |

### The prompt

```text
Create a Vue component named `ElevationProfile.vue` for our outdoor platform Utpost.



The component should display a tour's elevation profile using its recorded measurement points.



Our frontend uses Vue 3, TypeScript and the Composition API.



Use the existing project code provided as context:

- `client/src/views/TourDetailView.vue`
- `client/lib/tours.ts`
- `client/src/components/GuideCard.vue`
- The `TourLog` and `TourDetail` interfaces from `shared/src/types.ts`.

Return only the complete Vue component. Do not modify other project files or introduce new dependencies.
```
