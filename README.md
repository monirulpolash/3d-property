# 3D Property

A scroll-driven, fully procedural Three.js walkthrough of a villa, on its own: no headlines, no buttons, no page copy. Scroll to move the camera.

## Run

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

No build step. `scene.js` mounts into any element with `createWalkthrough(container, options)`; see `index.html`. three.js r160 is loaded from unpkg (pinned version).

## License

MIT, see `LICENSE`. Third-party notes in `THIRD_PARTY_NOTICES.md`.
