# AI i flödet

*Skrivs i M11. Här står vad ni har kopplat in, hur ofta det har rätt och vilka regler ni har för det. Underlaget är era egna PR:ar, inte labbens. Ni ska kunna säga när ni litar på kommentaren och när ni inte gör det – med exempel.*

## Vad vi kopplade in

We integrated an AI review workflow into GitHub Actions that runs when a pull request is opened or updated in our repository. It reviews code changes in `client/src` and `api/src`, excluding generated types in `client/src/gql`, and posts review suggestions as a pull request comment without approving or merging the PR.

The actual token usage and cost have not yet been measured because the initial PR (#204) contained no changes in the reviewed code folders.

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

*Minst tre punkter ur AI-kommentarer på era egna PR:ar. Minst en där granskningen hade fel eller inte kunde veta.*

| PR | Punkten i några ord | Träff / miss / oavgjord | Varför | Vad vi gjorde |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## Våra regler

*Tre till fem rader. När läser ni kommentaren, vem svarar på den, vad händer när ni inte håller med, och vad får modellen aldrig avgöra?*

## Den genererade komponenten

*En Vue-komponent i ert Utpost som en språkmodell skrev först och ni sedan gjorde till er egen.*

| | |
|---|---|
| Prompten | |
| Commiten med den genererade koden, orörd | |
| PR:en med anpassningarna | |
| Det vi ändrade, och varför (tre saker räcker) | |
| Det modellen gissade som inte stämde med vårt repo | |
