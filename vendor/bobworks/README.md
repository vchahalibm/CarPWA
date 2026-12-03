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
