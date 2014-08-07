These repos won't work directly with browserify, but instead with [Chris Dickinson](http://github.com/chrisdickinson/)'s [glslify](http://github.com/chrisdickinson/glslify): a node-style module system for GLSL code that lets you publish shaders to npm.

## General ##

### [glsl-easings](https://github.com/hughsk/glsl-easings) ###
Robert Penner's easing functions ported to GLSL.

### [glsl-hsv2rgb](https://github.com/hughsk/glsl-hsv2rgb) ###
Fast GLSL conversion from HSV color to RGB.

### [glsl-noise](https://github.com/hughsk/glsl-noise) ###
webgl-noise shaders ported to work with glslify.

### [glsl-random](https://github.com/mattdesl/glsl-random) ###
basic pseudo-random 2D noise utility

### [glsl-luma](http://github.com/hughsk/glsl-luma) ###
Get the luma (brightness) of an RGB color in GLSL. Useful for converting images to greyscale.

## Lighting ##

### [glsl-directional-light](https://github.com/hughsk/glsl-directional-light) ###
A reusable directional light function.

### [glsl-point-light](https://github.com/hughsk/glsl-point-light) ###
A reusable point light function.

### [glsl-hemisphere-light](https://github.com/hughsk/glsl-hemisphere-light) ###
A reusable hemisphere light function.

### [matcap](http://github.com/hughsk/matcap) ###
GLSL shaders for calculating/rendering [Spherical Environment Maps](http://www.clicktorelease.com/blog/creating-spherical-environment-mapping-shader), or "matcaps".

## Post-Processing ##

### [glsl-dither](https://github.com/hughsk/glsl-dither) ###
Bayer matrix dithering in GLSL – useful for making your renders look like they came from the 90s.

### [glsl-lut](https://github.com/mattdesl/glsl-lut) ###
Lookup table based color transforms for advanced filters like color balance, contrast, selective color, etc.

### [glsl-fxaa](https://github.com/mattdesl/glsl-fxaa) ###
Fast Approximate Anti-Aliasing, a screen-space AA technique that is ideal if you are doing other post-processing passes (since WebGL only supports MSAA on some browsers, and only on the main buffer). 

## Environment ##

### [glsl-fog](https://github.com/hughsk/glsl-fog) ###
Basic fog functions for GLSL.

## GLSL Transform Streams ##

### [glslify-hex](https://github.com/hughsk/glslify-hex) ###
A transform stream for glslify that replaces CSS-style hexadecimal colors with `vec3/vec4` definitions.

### [glslify-import](https://github.com/hughsk/glslify-import) ###
A transform stream for glslify that adds an `import` directive to your shaders.

## JavaScript Transform Streams ##

### [glslify-live](http://github.com/hughsk/glslify-live) ###
A development transform that transparently adds live reloading to your glslify shaders.

### [glslify-optimize](https://github.com/hughsk/glslify-optimize) ###
Optimizes your glslify shaders for low-powered/mobile devices.