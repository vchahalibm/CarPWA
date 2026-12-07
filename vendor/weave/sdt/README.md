Copies of SDT's codecs (CarPlayPwa/CarPWA/tools/SDT), unchanged: sdt-visual.js and sdt-visual-worker.js (lib/: screen to
camera, Reed-Solomon, fountain), modem/ (js/modem/: the acoustic modem, its error correction and short messages), air.js, audio.js, resample.js and
recorder-worklet.js (js/: the microphone and speaker, with listening before speaking). Change
them in SDT, then copy them here; `npm test` (test/sdt-copies.test.js) fails while a copy differs.
