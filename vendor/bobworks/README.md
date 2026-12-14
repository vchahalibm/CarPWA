# @bobworks/pipeline (vendored build)

`pipeline.js` is a build of Bobworks/Pipeline (our own library), the global `BobPipeline`: the watchers' detectors
(`BobPipeline.Watchers`, which js/watch.js hands to), items, segments, recipes and scrubbing, so a watcher decides the
same way in NaoMuse, CamGen and SangamServe. NaoMuse allows no npm packages, so it carries this file. Don't edit it:
change the library and rebuild:

    node ../../../Pipeline/scripts/vendor.mjs vendor/bobworks/pipeline.js          (from this repository's root)
    node tests/pipeline-vendored.cjs                                               (checks it is the current build)

`attention-view.js` is a copy of Bobworks/Attention (our own `@bobworks/attention`): `<sangam-attention>`, the Attention
view CamGen, SangamServe and NaoMuse share (js/sangam.js `Sangam.view()` gives it its source). Don't edit it either:

    node ../../../Attention/scripts/vendor.mjs vendor/bobworks/attention-view.js     (from this repository's root)
    node tests/attention-vendored.cjs                                              (checks it is the current copy)

`choreo-view.js` is a copy of Bobworks/Pipeline's `ui/choreo-view.js` (an ES module: `mountChoreo`, `mountLab`): Sangam
Choreograph's screen, the same in CamGen and SangamServe. js/choreo.js loads it on first open (Attention › Choreograph)
with what SangamServe said for your space. Don't edit it either:

    node tools/vendor-choreo.mjs                                                   (from this repository's root)
    node tests/choreo-vendored.cjs                                                 (checks it is the current copy)

`pipeline.js` also carries the library's content as `BobPipeline.CONTENT` (prompts, playbooks, and the meeting sites:
`CONTENT.meeting`, how Join / Host / Leave drive Teams on the web; desktop/meeting.js).

`identity.js` is a one-file build of Bobworks/Identity (`@bobworks/identity`): the person key (fingerprint, device
vouches, the roster's person part) and the one pairing (BWP1 offers, BWA1 answers, six digits). js/sangam.js loads it
on first use: the vouch NaoMuse gives SangamServe when it hands its mesh over (so the person's fingerprint stays), and
pasting a BWP1 code. `localauth.js` is Bobworks/LocalAuth's web side (`@bobworks/localauth`): the gate js/gate.js uses
(a passkey: Face ID / Touch ID; else a password). Don't edit either:

    node ../../../Identity/scripts/vendor.mjs vendor/bobworks/identity.js     (from this repository's root)
    node ../../../LocalAuth/scripts/vendor.mjs vendor/bobworks/localauth.js
    node tests/identity-vendored.cjs; node tests/localauth-vendored.cjs   (check they are the current builds)
