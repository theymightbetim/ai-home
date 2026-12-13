# Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Clean, correct code that lets an unauthenticated caller reach another tenant's data → **Readability pass, Security fail.**
- A correct, well-written fix to one endpoint that changes a shared helper's output for every other caller → **Spec pass, Risk fail.**
- A correct change whose new test only asserts that a mock was called, so it still passes with the change reverted → **Spec pass, Tests fail.**

Reporting them separately stops one axis from masking another. Merging or reranking findings across axes brings the masking back, which is why the report keeps one section per axis and names no single worst issue overall.
