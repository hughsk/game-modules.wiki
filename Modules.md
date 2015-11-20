Here's a list of modules that work well for games with browserify. Feel free
to add your own, the more the merrier.

### Projects/Frameworks ###

#### [stack.gl](http://stack.gl/) ####

stack.gl is an open software ecosystem for WebGL. You can find a full list of packages [here](http://stack.gl/packages/), many of which would be useful for game development.

#### [voxel.js](http://voxeljs.com/) ####

Modular minecraft in the browser! A lot of these modules were written for
and/or used in voxel.js - if you're getting started, you should try playing
with this first and consider creating a module.

#### [chem](https://github.com/superjoe30/chem) ####
A canvas-based 2D game engine and toolchain optimized for rapid development using browserify as its module system.

#### [crtrdg](http://crtrdg.github.io) ####

A small module-oriented 2D game framework.

#### [Excalibur](http://excaliburjs.com/) ####

Extensive framework, which [added browserify support in v0.3](https://github.com/excaliburjs/Excalibur/issues/312).

### Development/Tools ###

#### [beefy](http://github.com/chrisdickinson/beefy) ####
A quick-setup development server for building projects with browserify.

#### [glslify](https://github.com/chrisdickinson/glslify) ####
A module system for GLSL that operates similarly to browserify.

#### [webworkify](https://github.com/substack/webworkify) ####
launch a web worker that can require() in the browser with browserify.

### General ###

#### [game-shell](http://github.com/mikolalysenko/game-shell) ####
Ready to go JavaScript shell for games or other interactive demos.

#### [workerstream](https://github.com/maxogden/workerstream) ####
Use HTML5 web workers with the node stream API.

### Algorithms ###

#### [a-star](https://github.com/superjoe30/node-astar) ####
[A* search algorithm](http://en.wikipedia.org/wiki/A*_search_algorithm).

#### [fov-2d](http://github.com/noffle/fov-2d) ####
Test whether a point is in an observer's field-of-view.

#### [lsb](http://github.com/hughsk/lsb) ####
Hide string data in the least-significant bits of an array - useful for
embedding save files in screenshots, for example.


### Handling Time ###

#### [raf](http://github.com/chrisdickinson/raf) ####
requestAnimationFrame wrapper/polyfill.

#### [tic](http://github.com/shama/tic) ####
Game loop-friendly timeout/interval methods.

#### [fps](http://github.com/hughsk/fps) ####
A simple FPS counter.

#### [ticker](http://github.com/hughsk/ticker) ####
Semi-fixed timestep for more robust game loops.

#### [delta-timer](http://github.com/hughsk/delta-timer) ####
A small module for keeping track of time in animations and games.

#### [right-now](http://github.com/hughsk/right-now) ####
Get the most accurate possible timestamp available to your environment:
useful for animation loops and precision benchmarking.

#### [gameloop](http://github.com/sethvincent/gameloop) ####
The core methods/events of a game loop: start, end, pause, resume, update, draw. Uses requestAnimationFrame for updates.

### Procedural Generation ###

#### [spatial-noise](http://github.com/mikolalysenko/spatial-noise) ####
Spatially deterministic noise generators - 1D, 2D, 3D and 4D - in JavaScript.

#### [js.perlin](https://github.com/maxogden/js.perlin) ####
A JS [Perlin Noise](http://en.wikipedia.org/wiki/Perlin_noise) implementation.

#### [perlin-noise](https://github.com/superjoe30/node-perlin-noise) ####
Simple perlin noise generator.

#### [simplex-noise](https://github.com/jwagner/simplex-noise.js) ####
A JS [Simplex Noise](http://en.wikipedia.org/wiki/Simplex_noise)
implementation.

#### [cave-automata-2d](https://github.com/hughsk/cave-automata-2d) ####
Generates caves in a 2D grid using cellular automata.

### Input ###

#### [vkey](http://github.com/chrisdickinson/vkey) ####
An attempt to tame `ev.keyCode` across browsers, mapping keyboard keys
to human-readable names.

#### [kb-controls](https://github.com/maxogden/kb-controls) ####
Poll keyboard state during your game loop, instead of listening to keyboard
events directly.

#### [gkey](http://github.com/hughsk/gkey) ####
Human-readable button names for different brands of browser-compatible
Gamepads.

#### [gp-controls](https://github.com/hughsk/gp-controls) ####
A module for the HTML5 gamepad API, with a similar API to kb-controls.

#### [interact](http://github.com/chrisdickinson/interact) ####
A readable stream of mouse view events, wrapping up pointer-lock and drag-stream. Used for FPS controls in voxel.js.

#### [keycode](https://github.com/timoxley/keycode) ####
Convert between keyboard keycodes and keynames and vice versa.

#### [drag-stream](http://github.com/chrisdickinson/drag-stream) ####
A streaming API for mouse drag data, which can act as a substitute for
pointer lock if it's not available.

#### [pointer-lock](http://github.com/chrisdickinson/pointer-lock) ####
Pointer lock polyfill/wrapper API - take control of the user's mouse.

#### [pointer-trap](https://github.com/hughsk/pointer-trap) ####
"Trap" the player's cursor within a canvas element, to avoid accidentally
clicking outside of the screen and losing focus.

#### [mousetrap](http://github.com/component/mousetrap) ####
Simple library for handling keyboard shortcuts in Javascript.

#### [headtrackr](https://github.com/auduno/headtrackr) ####
Head-tracking in JavaScript using WebRTC's `getUserMedia`.

#### [fullscreen](http://github.com/chrisdickinson/fullscreen) ####
Fullscreen API wrapper/polyfill.

#### [game-controller](https://npmjs.org/package/game-controller) ####
A virtual game controller overlay for use on touchscreen devices.

#### [drag-and-drop-files](https://github.com/mikolalysenko/drag-and-drop-files) ####
Handle file drag-and-drop events without all the Yak shaving.

#### [mouse-event-offset](https://github.com/mattdesl/mouse-event-offset) ####
Get relative offsetX/offsetY for mouse events within a DOM element.

#### [is-undo-redo](https://github.com/mattdesl/is-undo-redo) ####
Bare-bones undo/redo key event check.

### Local Storage and Offline ###

#### [level.js](http://github.com/maxogden/level.js) ####
Offers [levelup](http://github.com/rvagg/node-levelup)'s API in the browser
for easier persistent storage with IndexedDB.

### Physics ###

#### [aabb-2d](https://github.com/chrisdickinson/aabb-2d) ####
2d axis aligned bounding boxes, for basic collision handling.

#### [aabb-3d](https://github.com/chrisdickinson/aabb-3d) ####
3d axis aligned bounding boxes, for basic collision handling.

#### [collide-2d-aabb-tilemap](https://github.com/noffle/collide-2d-aabb-tilemap) ####
Collision handling for bounding boxes and a tile map.

#### [collide-2d-tilemap](https://github.com/chrisdickinson/collide-2d-tilemap) ####
2d tilemap collisions made simple-ish.

#### [collide-3d-tilemap](https://github.com/chrisdickinson/collide-3d-tilemap) ####
3d tilemap collisions made simple-ish.

#### [raycast-2d-tilemap](https://github.com/noffle/raycast-2d-tilemap) ####
Test a ray for intersections against a 2D tile map.

#### [spatial-events](https://github.com/chrisdickinson/spatial-events) ####
A spatially-aware EventEmitter, designed to work in 3d space with aabb-3d.

#### [spatial-trigger](https://github.com/chrisdickinson/spatial-trigger) ####
Trigger events by combining aabb-3d and spatial-events.

#### [topdown-physics](https://github.com/hughsk/topdown-physics) ####
Basic, grid-based, 2D top-down player physics for continuous ndarrays.

#### [box2dweb-commonjs](http://npmjs.org/package/box2dweb-commonjs) ####
A CommonJS-friendly version of [box2dweb](http://code.google.com/p/box2dweb/).

#### [box2d-events](https://github.com/hughsk/box2d-events) ####
Wraps box2dweb's ContactListeners to enable an EventEmitter API for both the
whole world and individual fixtures.

#### [box2d-player](https://github.com/hughsk/box2d-player) ####
A jumping player for quick prototyping/demos.

#### [continuous-box2d](https://github.com/hughsk/continuous-box2d) ####
Automatically create and remove bodies to fit a
[continuous ndarray](http://github.com/hughsk/ndarray-continuous), so you can
get an infinite grid with realistic physics.

#### [chipmunk](https://github.com/josephg/chipmunk-js) ####
2D physics engine. See [chipmunk-physics](http://chipmunk-physics.net/).

#### [boids](https://github.com/hughsk/boids) ####
A lightweight implementation of Craig Reynold's Boids algorithm.

#### [box-collide](https://github.com/substack/box-collide) ####
Return whether two boxes or points are colliding in 2d.

#### [point-circle-collision](https://github.com/mattdesl/point-circle-collision)
Return true if a point is inside a circle.

#### [line-circle-collision](https://github.com/mattdesl/is-undo-redo)
Return true if a circle and line collide. 

### Data Structures ###

#### [ndarray](http://github.com/mikolalysenko/ndarray) ####
A very flexible multi-dimensional array for JavaScript, worthy of its
own section...

#### [segment-tree](https://github.com/mikolalysenko/segment-tree) ####
A minimal implementation of a segment tree for storing run-length encoded arrays with updates.

#### [morton-page](https://github.com/mikolalysenko/morton-page) ####
A data structure for maintaining a list of pages keyed by (also known as z-order or interleaving).
Useful for increasing speed and reducing object allocations.

#### [circular-list](https://github.com/hughsk/circular-list) ####
A circular linked list - handy for situations when you're adding/removing a lot of objects
in quick succession, and don't need to be able to index them.

#### [object-pool](https://github.com/hughsk/object-pool) ####
A convenience module for pooling/recycling objects easily.

### Gameplay ###

#### [leveler](https://github.com/shama/leveler) ####
A streaming stat leveling API, for classic RPG XP stats systems.

### Graphics ###

#### [cam3d](https://www.npmjs.org/package/cam3d)
3D perspective and orthographic camera utilities for Canvas, Dom, or WebGL.

#### [interpolation](https://www.npmjs.org/package/interpolation)
Bare-bones [linear interpolation](http://en.wikipedia.org/wiki/Linear_interpolation) and [smoothstep](http://en.wikipedia.org/wiki/Smoothstep) functions.

#### [cubic-hermite](https://github.com/mikolalysenko/cubic-hermite) ####
[Cubic Hermite](http://en.wikipedia.org/wiki/Cubic_Hermite_spline) splines
for smooth curves and interpolation.

#### [vishull2d](http://github.com/mikolalysenko/vishull2d) ####
Computes the visible region from a point. Useful for 2D lighting.

#### [canvas-splitter](http://github.com/hughsk/canvas-splitter) ####
Splits a canvas into smaller canvas "sprite" elements.

#### [lut](http://github.com/hughsk/lut) ####
Render RGB lookup tables to a canvas, e.g. for color grading.

#### [opaque](http://github.com/hughsk/opaque) ####
Detect if an image/canvas has any transparent pixels.

#### [atlaspack](https://github.com/shama/atlaspack) ####
Pack rectangles (or images) into a rectangle (or canvas texture atlas).

#### [sprite-2d](https://github.com/sethvincent/sprite-2d) ####
Loop through frames of a spritesheet for 2d games & animations.

### Geometry ###

#### [greedy-mesher](http://github.com/mikolalysenko/greedy-mesher) ####
An n-dimensional greedy mesher for simplifying grid- or voxel-based meshes.
More info on why you'd want to use this on
[0fps](http://0fps.wordpress.com/2012/06/30/meshing-in-a-minecraft-game/).

#### [isosurface](https://github.com/mikolalysenko/isosurface) ####
Generate smooth 3D meshes of an
[isosurface](http://en.wikipedia.org/wiki/Isosurface) volume.

#### [conway-hart](https://github.com/mikolalysenko/conway-hart) ####
Generates polyhedra described with [Conway polyhedral notation](http://en.wikipedia.org/wiki/Conway_polyhedron_notation).

#### [box-frustum](https://github.com/mikolalysenko/box-frustum) ####
Used to detect if an axis-aligned bounding box is within a camera's view.

#### [eye-vector](http://github.com/hughsk/eye-vector) ####
Extract the eye vector (camera position) from a view matrix - useful if you're using something like
[orbit-camera](http://github.com/mikolalysenko/orbit-camera) where the
resulting position isn't provided for you.

#### [orbit-camera](http://github.com/mikolalysenko/orbit-camera) ####
A simple arcball camera built on top of gl-matrix.

#### [triangle-normal](https://github.com/hughsk/triangle-normal) ####
Computes the normal vector of a single triangle's face.

#### [heightmap-mesher](https://github.com/hughsk/heightmap-mesher) ####
Takes a heightmap stored as a 2D [ndarray](http://github.com/hughsk/ndarray/) and generates
a 3D mesh for you to use (stored in a `Float32Array`).

#### [face-normals](https://github.com/hughsk/face-normals) ####
Given an array of triangles' vertices, return a `Float32Array` of their normal vectors.
Used for purely "flat" shading, e.g. in low-poly art.

#### [normals](http://github.com/mikolalysenko/normals) ####
Given a list of vertices and faces, generate the normals for a triangle mesh.
Offers methods for both flat and smooth shading (face and vertex normals,
respectively).

#### [mesh-normals](http://github.com/hughsk/mesh-normals) ####
Given a list of vertices and faces, generate the normals for a triangle mesh.
Intended for semi-flat shading: it calculates both the vertex and face normals,
and lerps them based on a "smoothness" variable.

#### [unindex-mesh](http://github.com/hughsk/unindex-mesh) ####
Takes a list of vertices and faces, giving you back an array of individual
triangles. Can use this to properly calculate face normals, making it possible
to pull off the "low poly" look.

### WebGL/GLSL ###

#### [kami](https://www.npmjs.org/package/kami)

A lightweight WebGL renderer and set of low-level utilities for context management, sprite batching, texture handling, shader compilation, and vertex data.

#### [gl-matrix](https://github.com/toji/gl-matrix) ####
Javascript Matrix and Vector library for High Performance WebGL apps. Also see [gl-mat4](https://github.com/stackgl/gl-mat4) and [gl-mat3](https://github.com/stackgl/gl-mat3).

#### [gl-now](http://github.com/mikolalysenko/gl-now) ####
An extension of [game-shell](http://github.com/mikolalysenko/game-shell)
that includes a WebGL-enabled canvas.

#### [gl-fbo](http://github.com/mikolalysenko/gl-fbo) ####
A lightweight wrapper for WebGL framebuffers.

#### [gl-shader](http://github.com/mikolalysenko/gl-shader) ####
A lightweight wrapper for WebGL shaders.

#### [gl-texture2d](http://github.com/mikolalysenko/gl-texture2d) ####
An [ndarray](http://github.com/mikolalysenko/ndarray)-compatible wrapper for
WebGLTexture objects.

#### [glsl-exports](http://github.com/mikolalysenko/glsl-exports) ####
Finds all the uniforms and attributes for a fragment shader.

#### [gl-catch-context](http://github.com/hughsk/gl-catch-context) ####
Retrieve any newly created WebGL contexts as they're being created. Useful for
instrumentation.

#### [gl-shader-hook](http://github.com/hughsk/gl-shader-hook) ####
Instruments WebGL shaders to keep track of updates and modify existing shaders
on the fly. Basically all you need to build a basic version of Firefox's
[GLSL shader editor](https://developer.mozilla.org/en-US/docs/Tools/Shader_Editor)!

#### [webgl-texture3d](http://github.com/hughsk/webgl-texture3d) ####
Workaround GLSL function for using 3D textures in WebGL.

#### [ao-mesher](https://github.com/mikolalysenko/ao-mesher) ####
A voxel mesher for ndarrays that handles ambient occlusion and transparency.

#### [ao-shader](https://github.com/mikolalysenko/ao-shader) ####
Shader for use with ao-mesher.

#### [gl-quad](https://www.npmjs.org/package/gl-quad) ####
Draws a quad to the screen.

#### [gl-textured-quad](https://www.npmjs.org/package/gl-textured-quad) ####
Draws a textured quad to the screen.

#### [gl-vignette-background](https://www.npmjs.org/package/gl-vignette-background) ####
Draws a soft vignette background, using gl-quad. 

### glslify ###

These repos won't work directly with browserify, but instead with [Chris Dickinson](http://github.com/chrisdickinson)'s [glslify](http://github.com/chrisdickinson/glslify): the equivalent for GLSL code.

[List of glslify modules](https://github.com/hughsk/game-modules/wiki/glslify)

### Audio ###

#### [web-audio-analyser](https://github.com/hughsk/web-audio-analyser) ####
WebAudio analyser for frequencies and waveform data.

#### [detect-pitch](http://github.com/mikolalysenko/detect-pitch) ####
Low-level pitch detection module.

#### [jsynth](https://github.com/NHQ/jsynth) ####
Generate audio purely with JavaScript in the browser. Has a
[baudio](http://npmjs.org/package/baudio)-compatible API.
WebKit/Blink only.

### Asset Managment/Wrangling ###

#### [image-loaded](http://github.com/hughsk/image-loaded) ####
Calls a callback once/if an image has loaded.

#### [load-images](http://github.com/sethvincent/load-images) ####
Pre-load images for games, animations, etc. before the game starts.

#### [tmx](https://github.com/Schoonology/tmx) ####
A simple streaming TMX file parser - can be used to import maps made with the
Tiled editor into your HTML5 games.

#### [tmx-parser](https://github.com/superjoe30/node-tmx-parser) ####
Parse and load [tiled map editor](http://mapeditor.org) files into a JavaScript object. Supports all encoding types and all fields. See also [chem-tmx](https://github.com/superjoe30/chem-tmx) for a plugin that works directly with [chem](https://github.com/superjoe30/chem/).

#### [envify](https://github.com/hughsk/envify) ####
Browserify transform to bake Node-style environment variables into a script.

#### [uglifyify](https://github.com/hughsk/uglifyify) ####
A browserify transform to minify modules as they're loaded, resulting in
slightly smaller builds - best used with envify to allow for conditional
builds.

### Network I/O ###

#### [socket.io](https://github.com/learnboost/socket.io) ####
Realtime application framework for Node.JS, with HTML5 WebSockets and cross-browser fallbacks support.

#### [shoe](https://github.com/substack/shoe) ####
A streaming API for WebSocket module
[sockjs](https://github.com/sockjs/sockjs-node).

#### [sse-stream](https://github.com/chrisdickinson/sse-stream) ####
A streaming module for [Server-Sent Events](http://www.html5rocks.com/en/tutorials/eventsource/basics/),
an HTTP read-only alternative to websockets (it's much easier to deploy).

#### [peerjs](https://github.com/peers/peerjs) ####
Peer-to-peer data in the browser. A complete API wrapper for WebRTC's
P2P functionality.

### UI ###

#### [cettings](https://github.com/shama/cettings) ####
HTML settings inputs that work well for a game, e.g. setting keyboard bindings.

#### [comma-it](https://github.com/AvnerCohen/comma-it) ####
Add commas to numbers to turn them into amounts.

#### [zfill](https://github.com/superjoe30/node-zfill) ####
Simple function to pad a number with zeroes.

### Design Patterns ###

#### [bindle](https://github.com/hughsk/bindle) ####
An EventEmitter-style base class, which lets you use a similar API without worrying about
duplicate the functions/objects that come with each listener/event. Useful in situations
where you might want *a lot* of listeners with matching events and handlers.

#### [bindlestiff](https://github.com/hughsk/bindlestiff) ####
A light entity/component system that should integrate easily with other projects.

#### [nano-ecs](https://github.com/noffle/nano-ecs) ####
A nano-sized entity-component-system module that does one thing well: creating and managing a set of entities and their components.