# Bloch Ball Flow Explorer

An interactive picture of a matrix gradient flow on 2 × 2 states.

Open it here: https://gervaseus-beep.github.io/ntcr-demos/bloch-ball/

**Illustration only. Not a proof.**

## What you see

- **Marbles:** each marble is a 2 × 2 density matrix, drawn as a point in the Bloch ball.
- **Height:** the height is `p`, the top-left entry: `p = 1` at the north pole and `p = 0` at the south pole.
- **Motion:** the page moves every marble with the flow's field, in small numerical steps (fourth-order Runge–Kutta).
- **The slider `g`:** it sets the strength of the logarithmic term in the field.
- **Guide:** it suggests a first experiment: two marbles that start at the same height, one on the axis and one just off it.

## Sound from motion

Every sound comes from how the marbles actually move. Nothing is pre-recorded.

- **Pitch** follows the height `p`, from 165 Hz at the south pole to 520 Hz at the north pole.
- **Loudness** follows the marble's speed.
- **Brightness** follows its distance from the centre.
- **Overtones** follow the size of the off-diagonal field entry.

## Limits

- **Numbers, not proofs.** This is a numerical illustration. The paths are approximations.
- **The surface.** A path that comes very close to the surface of the ball is stopped just short of it, and the page says so.
- **The page's own checks** compare its field calculation with the written formula on sample states only. They give no error bound for other inputs or for the animated paths.
- **Where the proved results are:** in the published proof package, not on this page.
- **Screens:** it works best on a computer. Zoom uses a mouse wheel or trackpad; phones have no pinch-zoom yet.

## The page itself

- `index.html`, SHA-256 `02d4e3b10053757b40c1ca52962dd7530e15214bb8f3515ef150f98f597e7aca`.
- Tried on Chrome 159 (Ubuntu 26.04) and Chrome on Android.
- `preview.png` is the image that link previews show.

## Related work

- **The proof package and paper**, version 1.10: https://doi.org/10.5281/zenodo.25585108
- **All versions:** https://doi.org/10.5281/zenodo.24173290

## License

MIT, see [`LICENSE`](../LICENSE).
