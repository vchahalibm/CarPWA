# SDT Visual

Screen-to-camera transfer: Stage reads a document that a phone shows as SDT patterns (Document widget › From a phone's screen, in js/media.js).

These two files are copies of `tools/SDT/lib/sdt-visual.js` and `tools/SDT/lib/sdt-visual-worker.js`. Change them there, then copy them here. `node tools/SDT/test/visual.mjs` fails while the copies differ.

The phone side is the SDT app (https://vchahalibm.github.io/Tools/SDT/): Send by screen › Burst.
