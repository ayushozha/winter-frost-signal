# Spout Scout

Ride a whale’s water jet to light twelve ice beacons. Hold to aim, release to leap, and stick the landing as the floes drift.

[Open Spout Scout](https://winterlabs.srv1165436.hstgr.cloud/frost-signal/) · [Watch the 28-second film](https://winterlabs.srv1165436.hstgr.cloud/frost-signal/watch.html) · [Read the project notes](projects/frost-signal/README.md)

[![Spout Scout film poster](projects/frost-signal/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/frost-signal/watch.html)

Built for [Duomika Holiday & New Year AI Game Jam #1](https://duomika.com/jam). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/frost-signal/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/frost-signal/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py frost-signal
```

To test the hosted app and film playback, run `python test/flows.py frost-signal --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/frost-signal/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/1424a9bccc7739b7111580c7fb83364d6d534f47/projects/frost-signal/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/1424a9bccc7739b7111580c7fb83364d6d534f47/motion/frost-signal) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/frost-signal.mp4). The film’s SHA-256 digest is `fc57afee0411af11a1214cc22c727fef5cafb2caed9f4696816fc04e04a1301b`.
