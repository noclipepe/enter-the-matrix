# Enter the Matrix

Turn your webcam or any video into the falling green code from The Matrix, in 3D, live in your browser. Built entirely by **Claude Fable 5.2** from chat messages. No code was written by hand.

**Try it:** https://noclipepe.com/matrix/

![Enter the Matrix](preview.jpg)

## What it does

- **Camera or video.** Use your webcam, or drop any video file onto the page.
- **A real 3D figure made of code.** The person is cut out of the frame, given depth, and rebuilt as a cloud of falling glyphs you can rotate with the mouse.
- **Readable faces.** Faces get denser, smaller glyphs and a contrast boost, so you can still recognize who it is.
- **The room comes with you.** The background is built from the same code, dimmer, and remembered behind the person when they move.
- **Glitches like the film.** When tracking slips, the code lags for a moment instead of breaking, plus a GLITCH button to trigger it on demand.
- **Record and snapshot.** Save a clip or a PNG straight from the page.

Everything runs locally in your browser. Your camera and your videos are never uploaded anywhere.

## How it was made

- Fable 5.2, one starting prompt and a few rounds of feedback: about 25 minutes of model time and about $13 in API-equivalent cost.
- Same prompt raced against GPT-6.2 Astra. Fable's version won and became this tool.

## Run locally

It is a single `index.html`. Camera access needs `localhost` or https, so serve it with any static server:

```
python -m http.server
```

then open http://localhost:8000.

## Built on

- [three.js](https://threejs.org) for rendering (MIT)
- [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe) for person segmentation and face detection (Apache 2.0)
- [Transformers.js](https://huggingface.co/docs/transformers.js) with Depth Anything for depth (Apache 2.0)

Libraries and models load from public CDNs on first run.

Not affiliated with Warner Bros. or The Matrix.

## License

MIT
