## Simultaneous Development of NeuroMynerva and other dependent packages.

Before we demonstrate how to have simultaneous development of NeuroMynerva with dependent packages, you need to follow the instructions [here](https://github.com/FlyBrainLab/NeuroMynerva#-2-installdevelopuninstall-on-jupyterlab-3x) to first install the development version of NeuroMynerva.

We'll use the `neu3d` dependency as an example.
Suppose you have a folder called `FBL` with all the FlyBrainLab packages included within as follows:

```
FBL
├── FBLClient
├── neu3d         # develop this one
├── Neuroballad
└── NeuroMynerva  # also develop this one
```

We have 2 objectives here:
1. To make sure that `Neuromynerva` uses the local copy of `neu3d`
2. To make sure that any changes in `neu3d` is reflected within the compiled `neu3d.min.js`
3. To make sure that the updated `neu3d.min.js` is reflected in the built `NeuroMynerva`.

To do this we need to do the following steps:
1. Navigate to `neu3d` folder and `jlpm link` the local copy of the `neu3d` package:
```bash
$ cd neu3d
$ jlpm link 
yarn link v1.21.1
success Registered "neu3d".
info You can now run `yarn link "neu3d"` in the projects where you want to use this package and it will be used instead.
Done in 0.03s.
```
2. Navigate to `NeuroMynerva` folder and use the linked `neu3d` package:
```
$ cd ../NeuroMynerva
$ jlpm link "neu3d"
yarn link v1.21.1
success Using linked package for "neu3d".
Done in 0.39s.
```
3. Watch and rebuild for changes on _both_ sides:
```
$ jlpm run watch   # in Neuromynerva

# in a separate terminal
$ cd neu3d
$ npm run watch
```

Afterwards, any changes to `neu3d` package should trigger first a rebuilding of the `neu3d`:
```
asset neu3d.min.js 3.47 MiB [emitted] (name: main)
cached modules 3.15 MiB [cached] 40 modules
runtime modules 1.25 KiB 6 modules
./src/neu3d.js 62.7 KiB [built] [code generated]
webpack 5.72.0 compiled successfully in 145 ms
```
Followed by an update on the `NeuroMynerva` side:
```
Watch Compilation starting…

Removed old assets:  [ 'remoteEntry.db52a83904db47132e98.js' ]

Watch Compilation finished

assets by status 6.68 MiB [cached] 12 assets
assets by status 3.5 MiB [emitted]
  asset neu3d_lib_neu3d_min_js.1d8fbaf709110ad3e228.js 3.47 MiB [emitted] [immutable] 1 related asset
  asset remoteEntry.c2815236baea3ae7af0f.js 36.1 KiB [emitted] [immutable] (name: @flybrainlab/neuromynerva) 1 related asset
cached modules 6.03 MiB (javascript) 336 bytes (share-init) 882 bytes (consume-shared) [cached] 737 modules
runtime modules 26.2 KiB 13 modules
../neu3d/lib/neu3d.min.js 3.47 MiB [built] [code generated]
webpack 5.55.1 compiled successfully in 375 ms
```

You will need to refresh the browser to see the updated change.



