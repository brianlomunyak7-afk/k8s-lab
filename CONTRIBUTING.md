# Contributing

Thanks for helping make this course better!

## Quick fixes

Found a typo, broken link, or unclear sentence? Open a PR directly — no issue needed.

## Bigger changes

For new lessons, major rewrites, or new diagrams, open an issue first so we can discuss the approach.

## Style guide

- **Tone:** Conversational, not academic. Explain like you're helping a friend.
- **Analogies:** Every concept gets a real-world analogy before the technical explanation.
- **Lessons follow this structure:**
  1. Hook (one-liner)
  2. "Why does this exist?" (the problem)
  3. "How it works" (analogy + technical)
  4. Diagram (dual-panel SVG)
  5. Hands-on lab (numbered steps with expected output)
  6. "Test yourself" (3-4 questions with collapsed answers)
  7. "What's next" (one sentence bridge)
- **Length:** Keep lessons under 90 lines. Concise beats comprehensive.
- **Manifests:** Include `namespace: k8s-lab` and `app.kubernetes.io/` labels.

## SVG diagrams

Diagrams use a dual-panel layout (1100x420 viewBox):
- Left panel (green): real-world analogy
- Right panel (blue): Kubernetes technical view
- See any existing SVG in `course/images/` for the template.

## Running the labs

Make sure your changes work:

```bash
kind create cluster --name beginner-lab
kubectl apply -f manifests/namespace.yaml
```

Then walk through the lesson's lab steps.
