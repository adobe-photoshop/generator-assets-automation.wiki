# Here is a list of the tests

All tests assume non-artboard and png export unless specified.

* **3D-layer:** test for export of 3D layer within an Artboard with a custom color background
* **16bit-dither:** tests export to png with dither on
* **16bit-no-dither:** tests export to png with dither off (default)
* **100-layers:** performance test, exporting 100 png layers (shapes & text)
* **adjustment-clipping:** tests adjustment layer rendering and clipping 
* **adjustment-layer-1:** tests that a non-visible grouped adjustment layer is not applied to export
* **adjustment-layer-2:** tests that a non-visible grouped adjustment layer + layer is applied only to non-visible group export
* **adjustment-layer-3:** identical to adjustment-layer-2 test
* **all-file-types:** what is says, png8.png8, png24.png24, png32.png32, png.png, jpeg1.jpg1, jpeg50.jpg5, jpeg100.jpg10, gif.gif
* **ancestor-mask:** tests that a mask applied to a group does not effect the export of layers within
* **ancestor-mask-embedded:** .json included ”include-ancestor-masks": true, same as previous test but mask is applied to child
* **artboards:** exports 3 artboards to png at 50% w/transparency, jpg and png at 200% with artboard background color 
* **artboards-2:** tests export of different artboard backgrounds, shape layers that are outside artboards, png/jpg/gif/svg formats, visible and non-visible adjustment layers, and nested group/layer 
* **assets-issue-244:** test verifies there is no error when an empty folder group is included in an export
* **clipping:** test verifies that exported layers that extend off-canvas get appropriately clipped by doc bounds
* **color-space-conversion-default:** (off) test verified exported file is untagged sRGB 
* **color-space-conversion-off:** .json included to force off, test verified exported file is untagged sRGB
* **color-space-conversion-on:** json included to force on, test verified exported file is converted to tagged, sRGB (if none) or other Assigned profile
* **complex-vector-mask:** tests proper centering and clipping of a compound vector where subtracted anchor points are outside doc bounds
* **default-test:** tests output into layer defined folders, gif and png at 100% and 50%, also tests layer setting override for gif
* embedded-illustrator-resize: tests export of embedded smart object with effect, at 10x and within group
* **goodbye-world:** tests output into layer defined folder for png8, individual layer at png32
* **hello-world:** tests single layer png32 export
* **hidden_layer:** tests export of non-visible embedded smart object with an effect
* **interpolation-type:** .json included ”interpolation-type": "nearestNeighbor”, exports png at 1001% w/nearest neighbor as interpolation setting
* **layer-comps:** tests layer comp exports for position, effects, visibility at varied dimensions (200x200, ?x200, 33%) and png types (8, 24a, 32) also test error.txt generation for unsupported comp name
* **masks:** tests export of layer masks on shape, pixel and group layers at standard and 2x
* **png8-covert:** .json included "use-pngquant": false, exports png8 and 32 without pngquant
* **png8-pngquant:** .json included "use-pngquant": true, "max-compare-metric": 500, forces pngquant at higher quality
* **png24a:** tests variation on png24 with/without alpha, solid, and png32
* **resize-with-effects:** tests group with effect applied export to 1x, 2x, .5x and .33x 
* **rounded-rect-dumb-scaling:** tests png export of rounded rect shape at 1x, 2x, and .5x
* **rounded-rect-scale:** tests 1x and 2x png export (not sure how this differs from ^^)
* **rounded-rect-smart-scaling:** .json included "use-smart-scaling": true, same file as in rounded-rect-dumb-scaling test
* **scaled-layer-effects:** tests export of text layer with effect at .33x, .5x, 1x, 1.5x, 2x, 3.33x
* **scaled-layer-effects-2:** tests export of shape layer with effect at .5x, 1x, 2x
* **smart-object-pixel-scaling:** .json included "use-psd-smart-object-pixel-scaling": true, tests scaling of smart object 1x and 10x
* **smart-object-resize:** tests scaling of embedded smart object internal effect at 1x, 2x, .5x, and .33x
* **smart-object-resize-2:** tests scaling of embedded smart object shape and rather layers w/internal effect at 1x and 100x
* **webp-lossless:** .json included "webp-enabled": true, "webp-lossless": true, tests imagemagic export of webp at 75%
* **webp-lossy:** json included "webp-enabled": true, "webp-lossless": false, tests imagemagic export of webp at 75%
* **whole-doc-mask:** tests export of shape and pixel layer with empty layer mask applied to each layer
* **wildcards:** tests export of square shape at 288x? and ?x288 