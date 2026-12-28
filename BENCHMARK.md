# Paired token benchmark

No measurements are published yet; this plan is not proof of savings.

## Method

For each prompt, compare a baseline without the project with a treatment using one named skill or profile. Keep the model, version, settings, tools, workspace and task text identical. Start a fresh session for each run; record the activation method and verify the treatment loaded.

Run at least five pairs per prompt, alternating order. Test the chat skill and each Code profile separately. Record every failure and independently check quality; do not discard negative results.

## Starter prompts and checks

P1. Prompt: `Translate to English: "O arquivo foi salvo ontem."` Check: the file was saved yesterday.

P2. Prompt: `Return a JSON array of the even numbers in [3, 8, 11, 14].` Check: [8, 14].

P3. Prompt: `A train travels 120 km at 60 km/h, then 120 km at 40 km/h. What is its average speed?` Check: 48 km/h.

P4. Prompt: `A test passes locally but fails intermittently in CI. Suggest three possible causes and first checks without assuming logs.` Check: three plausible causes with actionable checks and no invented evidence.

## Measurement and reporting

Record provider-reported input, output, cache-read and cache-write usage for each run, including skill and tool overhead. Sum non-overlapping fields according to the provider's definitions. Visible response length is not total token usage; token totals are not necessarily cost.

For baseline total B and treatment total T, savings (%) = 100 * (B - T) / B when B > 0. Report per prompt and aggregate sums, quality pass rates, variability and failures. Publish raw rows with date, model, version, profile, prompt, replicate, order, usage fields, total and quality outcome. These four prompts are only a starter set, not representative proof.
