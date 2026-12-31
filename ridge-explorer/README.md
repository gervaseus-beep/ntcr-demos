# The Ridge Explorer

An interactive picture of a theorem about a boundary.

Open it here: https://gervaseus-beep.github.io/ntcr-demos/ridge-explorer/

**Illustration only. Not a proof.**

## In plain words

Think of two valleys with a ridge between them. A start exactly on the ridge slides along it to a resting point, X₂. Right beside it, as close as you like, there are starts that end in one valley (X₁) and starts that end in the other (X₃).

In the words of the paper (Theorem 9): among full-rank density matrices, in the range of settings where the flow has exactly three resting states, the starts that go to X₂ are exactly the boundary of the set of starts that go to X₁, and exactly the boundary of the set that goes to X₃.

## What you see

1. **Slide.** A start Y very close to the ridge slides toward X₂.
2. **Save.** The state is saved, and two copies get a tiny nudge, one to each side.
3. **Two replays.** Each copy runs on its own. One ends at X₁, the other at X₃.
4. **Rewind.** Both copies are run backward in time. They land right beside Y. So there are two starts next to Y that end in different valleys.

## Try this

- **Can you balance on the ridge?** Choose *Free drop* and tap as close to the white line as you can.
- **Make the nudge smaller.** The two copies stay together longer, and they land closer to Y.
- **Tap the picture** to start higher or lower.

## Limits

- **Numbers, not proofs.** The page follows the flow in small numerical steps (fourth-order Runge–Kutta, double precision).
- **One example.** It shows one dimension (d = 10,000), one setting (γ = 0.299213) and one symmetric family of states with three variables. The theorem covers much more.
- **The white line is an estimate** of the ridge.
- **The circle and cones** around X₂ are a sketch, not to scale.
- The page does not show that the boundary is smooth, in one piece, or without volume.

## The page itself

- `index.html`, SHA-256 `16ec3d4e3c2d7d9dc669e1b1869fbf7ea9088f673d9b90d3e8a5696aa6618d2d`.
- It works on computers and phones, upright or sideways. Tried in Chrome and Firefox on Linux; earlier versions were also tried on two Android phones.
- It loads nothing from other sites. `preview.png` is the image that link previews show.

## Related work

- **The proof package and paper**, version 1.12: https://doi.org/10.5281/zenodo.25771178
- **All versions:** https://doi.org/10.5281/zenodo.24173290

## License

MIT, see [`LICENSE`](../LICENSE).
