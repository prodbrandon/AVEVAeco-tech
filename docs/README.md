# TerraMind working notes

These notes are the index of this repository and the order to change it in. They describe the tree as it is on November 30, 2026. They are the plan for three jobs: make the web app faster and smaller, replace the forecast and sustainability path with something that measures a real future, and put a live model on Amazon Bedrock inside a $350 credit.

Read them in this order:

1. [Repository index](repo-index.md) — what each part of the tree is, and which parts the running app actually uses.
2. [What to do first](priorities.md) — the sequence. Later items depend on earlier ones.
3. [Web app](web-app.md) — Next.js structure, duplicate files, and the optimization list.
4. [Models and data](models-and-data.md) — the soil file, the live random forest, the unused scripts, and the Keras Tuner run.
5. [Bedrock and the credit](bedrock.md) — how to replace the OpenAI calls without spending the credit on idle services.

The product name in the UI is TerraMind. `package.json` still says `miningaiui`. The old Flask page in `templates/index.html` says ToxicPredict AI. Treat TerraMind as the name.
