# 3D Web Technologies for Building HTML-Based Racing Games

## Executive Summary

Browser-based racing games are increasingly viable on mainstream desktop and mobile hardware thanks to three foundational technologies: the WebGL 2.0 graphics API, a production-proven JavaScript renderer such as Three.js, and lightweight physics engines that run entirely in the browser. Modern guidance converges on a pragmatic stack: use WebGL 2.0 as the baseline for rendering; build your visuals with Three.js for fast iteration, PBR materials, shadows, and camera controls; choose physics wisely based on the fidelity–performance tradeoff (Ammo.js for Bullet-level features via WebAssembly, Cannon.js for simpler vehicles and fast iteration); deliver assets in glTF/GLB; and optimize relentlessly for draw calls, texture bandwidth, and memory. The operational stance should be: deliver a playable experience quickly, prove physics and visual foundations, then layer content, effects, and quality presets as performance headroom is measured and earned. HexGL—an open-source WebGL racing game built with Three.js—remains a salient proof point that rich, fast-paced racing is achievable in the browser when performance is treated as a product requirement rather than an afterthought.[^1][^2][^3][^4]



## Technology Landscape for Web-Based Racing Games

WebGL 2.0 underpins the current generation of browser-based 3D. It exposes a modern graphics pipeline aligned with OpenGL ES 3.0 capabilities such as instanced rendering, transform feedback, and multiple render targets, which are crucial for high-efficiency rendering of track environments, vehicles, and effects. Crucially, WebGL 2.0 support is now pervasive across all major browsers, removing a historical source of fragmentation and allowing developers to target a single, consistent baseline.[^1][^2] Three.js sits above WebGL as a productive scene graph, material, and loader ecosystem that accelerates development of core racing features: PBR car materials, shadow mapping, post-processing, loaders for glTF/GLB, and camera systems (chase, cinematic, orbit).[^3]

On the physics side, Ammo.js is a WebAssembly port of the Bullet engine and brings mature, feature-rich rigid-body dynamics, constraints, and collision detection to the web. Cannon.js offers a lighter-weight, pure JavaScript rigid-body engine with an approachable API and lower cognitive overhead—ideal for arcade-style vehicle behavior and fast prototyping. Oimo.js appears in some comparisons, but less detail is available in the sources at hand, so this report focuses on Ammo.js and Cannon.js as the practical choices for web racing.[^6][^12][^7][^9][^10][^11]

Finally, glTF/GLB has become the de facto 3D delivery format for the web. It is designed for fast transmission and loading, with broad renderer support, and integrates neatly with Three.js loaders. It is the recommended format for cars, tracks, and props in a racing game pipeline.[^4][^13]

To orient this stack, the following summary crystallizes the components and their roles.

Table 1. Summary of web racing components and their purpose
| Layer | Technology | Purpose in a Racing Game |
|---|---|---|
| Graphics API | WebGL 2.0 | GPU rendering baseline with ES 3.0 features (instancing, transform feedback); pervasive support across major browsers.[^1][^2] |
| Renderer | Three.js | Scene graph, cameras, PBR materials, shadows, post-processing, loaders (e.g., GLTFLoader), and utilities for efficient rendering.[^3] |
| Physics | Ammo.js (Bullet port) | High-fidelity rigid-body simulation, constraints, advanced collision; larger binary, better for realistic behavior on desktop; may struggle on complex mobile scenes.[^6][^12] |
| Physics | Cannon.js (pure JS) | Lightweight rigid-body engine; simple constraints; fast to integrate; good for arcade vehicles and mobile-friendly scenes.[^7][^8][^9] |
| Asset Format | glTF/GLB | Optimized delivery of 3D models; compact, interoperable; excellent tooling and CDN-based pipelines.[^4][^13] |



## Three.js Capabilities for Racing Game Graphics and Gameplay

Three.js addresses the core demands of a racing game: rendering the car, the track, and the surrounding world; composing lighting, shadows, and materials; and orchestrating cameras, input, and effects. The renderer is capable of high-quality visuals, including physically based rendering (PBR) and shadow mapping. For example, the official “webgl materials car” demo showcases PBR car materials, suggesting the visual bar modern web racers can achieve without custom shader work.[^14]

Camera design is central to player comfort and perceived speed. Chase cameras that smoothly follow the vehicle—implemented with lerping or spring-damper techniques—are standard for racing, as demonstrated in canonical car physics tutorials that combine a physics-driven vehicle with a smoothed follow camera.[^8] For track inspection, a development orbit camera helps QA and content teams; at runtime, however, raycasting can guard against camera penetration through meshes (e.g., the car or track walls) by constraining camera distance or opacity when the line of sight is obstructed.[^17]

Particle systems bring the world to life: dust and tire smoke at low speeds, dense plumes under heavy braking or drift, speed trails, and environmental effects like rain or dust storms. Three.js supports efficient point-sprite particle systems that can scale to hundreds of thousands of particles, provided material and texture usage are disciplined.[^18]

Finally, scene-level performance is a first-class concern. Techniques such as instancing (for repeated props like barriers, lights, or trees), mesh merging (for static track segments), and frustum/occlusion culling keep draw calls and vertex counts in check. Load-only-what-you-need strategies and pausing render loops when scenes are out of view can further stabilize the frame time on low-end devices.[^19][^20][^21]

### Vehicle Construction and Camera Systems

The most direct path to a drivable vehicle in the browser is to use a physics engine for the chassis and wheels, and synchronize Three.js meshes to the physics transforms each frame. A common pattern is a rigid body for the chassis, sphere or cylinder colliders for wheels, and hinge or raycast constraints to simulate suspension and steering. A canonical tutorial demonstrates a simplified car with hinge-constrained wheels, motorized drive (e.g., rear-wheel drive), keyboard controls for acceleration and steering, and a smooth chase camera using lerp for position and damping for orientation.[^8] The same tutorial illustrates shadow mapping for visual depth, a debug renderer to visualize physics bodies, and interactive GUI tuning of parameters—practices that are invaluable during balancing passes.

If you do not need full rigid-body dynamics, a kinematic approach can be sufficient: update velocity and yaw from inputs, integrate position, and fake weight transfer, slip angles, and drifting through differential steering and braking. A step-by-step racing example uses exactly this approach: two separate rotation values—one for the car body and one for the movement direction—introduce a controllable yaw angle during braking to create a convincing drift feel without a physics engine.[^16] The technique trades physical accuracy for predictability and performance, often a good choice for arcade-style racing on mobile.

### Raycasting and Collision

Raycasting serves two practical roles in a racing game: it provides “cheap” collision checks and ensures camera robustness. A well-known pattern prevents a camera (even when controlled via orbit-style inputs) from intersecting geometry by casting a ray from the target to the camera each frame. If an intersection is found within the target–camera distance, the camera is repositioned to the intersection point or the intersecting object is made semi-transparent to preserve visibility.[^17] For player collisions, raycasts from the car in the forward and downward directions can approximate ground contact, off-track detection, and simple wall impacts. As a rule of thumb, use physics colliders for authoritative vehicle–environment contact, and raycasting for lightweight queries (camera protection, triggers, AI line-of-sight) and editor/debug tools.

### Particles and VFX for Racing Effects

Racing games live and die by motion cues. Particles convey speed, weight, and traction loss. Three.js enables large particle counts through BufferGeometry and PointsMaterial, with particle sprites oriented to face the camera to keep overdraw manageable. A single texture atlas of smoke, spark, and debris sprites can support a variety of effects (dust puffs when landing jumps, brighter under hard braking, skid marks that fade over time). The key is to scale particle counts and texture lookups with device class: keep trails light on mobile, reduce lifetimes and emitter rates when the camera is far from the ground, and prefer single-pass materials.[^18]



## WebGL Performance Considerations for Standalone HTML Games

The performance envelope of a browser racing game is bounded by the number of draw calls, the cost of shading and post-processing, texture bandwidth, and memory pressure. Production teams should design for 60 FPS on desktop and aim for a stable 30 FPS on mobile, while continuously measuring and tuning. Core strategies include minimizing draw calls via batching, instancing, and mesh merging; aggressively compressing and mipmapping textures; simplifying shaders; and explicitly managing object lifetimes to avoid memory leaks.[^19][^20][^21][^22][^24]

Table 2. Bottlenecks and targeted techniques for WebGL racing games
| Bottleneck | What hurts performance | Techniques that help |
|---|---|---|
| CPU–GPU command overhead | Many small draws; frequent state changes | Batch by material; merge static meshes; instanced rendering for repeated props; reduce shader variants.[^19][^20] |
| Fragment shading cost | Complex lighting, many texture lookups, heavy post-processing | Bake static lighting; reduce per-pixel work; fewer render targets; use LUTs/buffers instead of runtime computation; cap post passes on mobile.[^19][^21] |
| Texture bandwidth | Large, uncompressed textures; frequent texture switches | Use compressed textures; atlases to minimize binds; mipmaps; stream textures on demand.[^19][^20][^24] |
| Geometry cost | High poly counts; excessive vertices/indexes | Simplify meshes; LOD by distance; frustum culling; shared vertex buffers.[^20][^21] |
| Memory pressure | Retained buffers, textures, materials; GC churn | Dispose resources; reuse geometries/materials; load/unload assets; hard-reload strategy for complex navigations when necessary.[^19][^22] |

### Rendering Pipeline and Draw Call Minimization

Every draw call incurs CPU overhead to prepare the pipeline and GPU work to rasterize geometry. Racing games often render repeated props (barriers, light posts, crowd elements) and modular track pieces. InstancedMesh in Three.js renders thousands of copies of the same geometry with different transforms in a single call, dramatically reducing command overhead. For static track geometry, merging submeshes into larger chunks reduces draw count without materially impacting culling granularity when implemented with spatial segmentation. These practices compound: fewer draw calls leave more time per frame for shading and post-processing headroom.[^19][^20]

### Textures, Shaders, and Post-Processing

Textures dominate both download size and frame time. Use compressed formats and mipmaps to lower memory and improve cache locality; size textures to their on-screen footprint and avoid sampling overhead in shaders. Mipmaps also reduce aliasing and shimmer without additional per-pixel work. Shaders should avoid branching and expensive functions, especially in the fragment stage; pack complex lookups into textures where possible (e.g., color grading, light cookies). For mobile, severely limit dynamic shadows, reflections, and post-processing passes.[^19][^20][^21]

### Memory, Loading, and Background Processing

Manage GPU resources explicitly: dispose BufferGeometry, textures, and materials when no longer needed; avoid retaining references that prevent garbage collection. Defer loading heavy scenes until the user is likely to engage; pause render loops when canvases are not visible to free CPU cycles. Where possible, offload heavy computation (AI, procedural track generation) to Web Workers. If your routing architecture makes deterministic cleanup difficult, a hard-reload strategy when navigating away from complex 3D pages can provide a clean slate at the expense of seamless navigation.[^19][^22][^26]

### Monitoring, Profiling, and Quality Presets

Instrument early. Use DevTools Performance to analyze frames, memory, and GPU activity; validate budgets during development, not at the end. Add a runtime stats overlay to watch draw calls, frame time, and heap size. Mirror the HexGL pattern and ship multiple quality presets (e.g., Mobile/Mainstream/Ultra) that toggle shadow resolution, particle counts, post-processing, and even physics solver iterations. Start from a “safe” baseline and allow players to opt up when their device can handle it.[^25][^4][^19]



## Best Practices for 3D Physics in Browsers

Physics architecture for a racing game balances accuracy, stability, and cost. At a high level, you have three layers: a physics simulation world, a synchronization layer that copies physics transforms into the renderer, and input/output for controls and AI. Inside the physics world, use broadphase and narrowphase collision, define materials with friction and restitution, and update with a fixed time step to maintain stability.[^6][^7][^9][^10]

Table 3. Engine comparison for browser-based vehicle physics
| Criterion | Ammo.js (Bullet port) | Cannon.js (pure JS) |
|---|---|---|
| Implementation | Emscripten port of Bullet (C++ → JS/WASM) | Pure JavaScript |
| Feature set | Mature constraints, advanced collision, multiple shapes including triangle meshes and convex hulls | Simpler constraints and shapes; fast to integrate |
| Binary size | Larger JS/WASM payload | Smaller payload |
| Mobile performance | Can struggle on complex scenes | Often lighter; better fit for arcade and mobile |
| Maintenance | Based on battle-tested Bullet; widely used | Community-driven; widely used for web examples |
| Use cases | Realistic handling, complex track geometry, robust collision | Arcade vehicles, rapid iteration, mobile-first gameplay |

Ammo.js and Cannon.js each excel when matched to the right goals.[^6][^12][^7][^9][^10][^11]

### Physics Engine Selection and Trade-offs

- Choose Ammo.js when you need realism and robustness: accurate wheel–ground interaction, complex constraints, and reliable collision against detailed track meshes. Be mindful of payload size and mobile performance; tune solver iterations and broadphase settings for your device targets.[^6][^12]
- Choose Cannon.js when you need a lighter footprint and faster integration for arcade-style handling. It is approachable, and many canonical examples demonstrate car physics and constraints. This often makes it a better fit for mobile-first racers or teams that prioritize iteration speed over physical exactness.[^7][^8][^9][^10][^11]

### Vehicle Constraints and Simulation Loop

A simple yet effective vehicle uses a rigid body for the chassis and sphere or cylinder colliders for wheels, connected via hinge constraints for rotation and motorized drive on the rear axle. Suspension can be approximated via spring limits or a raycast vehicle pattern (more common in Ammo.js). Controls map throttle, brake, and steering to motor speeds and hinge limits. The simulation loop advances the physics world with a fixed time step; after each step, extract transforms and update the Three.js meshes. Avoid erratic timestep jumps by accumulating deltas and substepping when necessary; use a reset function to recover from rollovers or falls.[^8][^6][^7]

### Collision Filtering and Spatial Concerns

Use collision groups and masks to prevent unnecessary contacts (e.g., wheels colliding with decorative props), and to guarantee that only relevant pairs—vehicle versus track, vehicle versus opponent—produce contacts. Ammo.js exposes bitmask-based group/mask filtering, and the principle is simple: a collision occurs only if the mask of A includes B’s group and the mask of B includes A’s group. This reduces narrowphase work and improves stability by avoiding “noisy” contacts.[^6]



## 3D Model Loading and Optimization Techniques for Web Games

Modern web racing games should standardize on glTF/GLB. It is designed for efficient transmission and loading, integrates with Three.js, and enjoys broad tool support. Combine glTF/GLB with a disciplined optimization pipeline: compress textures (e.g., KTX2/Basis), size them appropriately, bake lighting where feasible, use levels of detail (LOD) for both geometry and textures, and stream assets progressively from a CDN. Validate in development with Lighthouse and PageSpeed and in-editor with Three.js tools.[^4][^13][^24]

Table 4. 3D web optimization playbook
| Area | What to do | Why it matters |
|---|---|---|
| Formats | Use glTF/GLB; avoid legacy OBJ/FBX for runtime delivery | Faster loads, smaller files, broad support |
| Geometry | Decimate meshes; remove hidden vertices; share buffers | Lower vertex counts and memory |
| Textures | Compress (KTX2/Basis), downscale, atlas, mipmap | Smaller downloads, fewer cache misses |
| Lighting | Bake for static track and environment | Slash runtime shading cost |
| LOD | Distance-based LOD for cars and props | Match detail to visibility |
| Delivery | CDN, HTTP/2+, lazy/progressive loading | Reduce time-to-play |
| Validation | Lighthouse, PageSpeed, Three.js Editor | Catch regressions early |

### Formats and Delivery

Export to glTF/GLB from your DCC (e.g., Blender), including embedded or external textures as appropriate. Host assets on a CDN to minimize latency and leverage global caching. Stream the minimum viable scene on startup, then progressively load higher-detail LODs and optional environments. This approach keeps the first interaction fast while the best visuals trickle in.[^4]

### Geometry and Texture Optimization

Compress textures and atlas them to cut both download size and state changes. Generate mipmaps to reduce aliasing and improve cache behavior. For geometry, decimate where it won’t be noticed (e.g., far LODs) and eliminate faces that never contribute to the image (concave cavities never visible to the camera). Reuse materials to reduce variant proliferation and thus draw calls.[^13][^4]



## Case Studies and Practical Examples

HexGL remains the canonical proof that WebGL racing can be fast, polished, and engaging. It shipped with multiple quality presets (Mobile, Mainstream, Ultra) to accommodate different GPUs, and its source is available under the permissive MIT license. The project underscores two timeless lessons: design for variability in device capability, and test early across browsers.[^5]

Community tutorials demonstrate the spectrum from arcade-style drift without a physics engine to more realistic vehicles powered by Cannon.js or Ammo.js. A kinematic drifting example separates body rotation from movement direction to create controllable oversteer, while a Cannon.js car uses hinge constraints, motorized wheels, a follow camera, and shadow mapping to demonstrate a complete baseline vehicle.[^16][^8]

For PBR materials, the official Three.js car materials example shows modern physically based shading for vehicle bodies, glass, and details—demonstrating the level of fidelity achievable without bespoke shaders and providing a template for material setup.[^14] The Three.js forums and community showcases are also rich with vehicle prototypes and physics discussions, offering a pool of patterns and pitfalls to learn from.[^15]

Table 5. HexGL quality presets and intended device classes
| Preset | Intended for | Typical trade-offs |
|---|---|---|
| Mobile | Integrated GPUs and phones | Lower resolution, reduced shadows, fewer effects, capped particles |
| Mainstream | Midrange desktop and laptop GPUs | Balanced shadows and post-processing, moderate particle counts |
| Ultra | High-end desktop GPUs | Higher resolution, complex shadows, richer effects and materials |

These presets are not only about visuals; they are also a way to keep physics and AI stable across device classes by scaling solver iterations and update rates where needed.[^5][^4]



## Integration Blueprint: From Prototype to Production

Moving from a working prototype to a production-ready racer is primarily about hardening the architecture, instrumentation, and asset pipeline, while adding a device-aware quality system.

Core architecture. Start with a single scene and a proven rendering loop. Use GLTFLoader to load the car and track. Integrate your physics engine of choice, and implement a deterministic synchronization layer that updates mesh transforms from physics each frame. Build the camera as a pluggable component with a chase implementation and a raycast guard to avoid clipping. Instrument a minimal stats overlay to track frame time and draw calls.[^3][^8][^19]

Performance tiering. Define Mobile/Mainstream/Ultra profiles that toggle quality knobs and physics costs. On mobile, reduce texture sizes, simplify shadows, and cap particles; reduce physics solver iterations if needed. Expose these toggles in an in-game settings menu. HexGL’s presets provide a historic reference and a user-facing pattern for this strategy.[^4]

Asset management. Build a pipeline that outputs glTF/GLB, compresses textures (e.g., KTX2/Basis), generates mipmaps, and creates LOD variants. Serve via CDN, enable HTTP compression, and adopt a progressive loading plan: minimal track and car at startup, then load far-LOD assets and optional environments as the player progresses. Validate with Lighthouse and PageSpeed; fix regressions in CI before they ship.[^13][^24][^4]

Physics integration. Choose Cannon.js for arcade handling and mobile-first performance; choose Ammo.js for realistic vehicles and complex environments. Implement collision filtering to avoid expensive or irrelevant contacts, and expose GUI controls to tune friction, suspension, and motor parameters in real time during development. Keep a “reset” affordance for QA.[^6][^12][^7][^8][^9][^10][^11]

Profiling and test. Use DevTools Performance regularly to inspect CPU/GPU activity, memory usage, and GC events. Add runtime counters for draw calls and frame time. Test early across browsers and OSes; mobile devices, in particular, will stress your assumptions about memory and shader cost. Build synthetic benches for worst-case track segments and stress particle systems.[^25][^19]

Table 6. Release-readiness checklist
| Area | Item | Target/Practice |
|---|---|---|
| Assets | glTF/GLB pipeline | Validated exports, compressed textures, mipmaps, LODs |
| Delivery | CDN + HTTP compression | HTTP/2+, cache headers, preloading critical path |
| Rendering | Draw calls, shader cost | Within budget for target tier; instancing/merging applied |
| Textures | Compression + atlases | KTX2/Basis where supported; atlases for common textures |
| Physics | Stability and filtering | Fixed time step; group/mask filtering; reset function |
| Cameras | Chase + guard | Smoothed follow; raycast protection against clipping |
| Particles | Device-scaled counts | Mobile caps; trail LODs; texture atlas reuse |
| QA | Profiling | DevTools Performance traces; runtime stats overlay |
| Compatibility | Browsers/OS | Smoke tests across major browsers and devices |
| Fallbacks | Feature toggles | Quality presets; graceful degradation on failures |



## Tooling, Testing, and Browser Compatibility

Target WebGL 2.0 across all major browsers; this is the baseline that simplifies decisions and enables modern GPU features. Use the WebGL Report to confirm capabilities and leverage the Khronos announcement as a confidence anchor for broad support. Where device differences are unavoidable, detect capabilities and degrade gracefully.[^1][^2][^27]

For debugging and profiling, DevTools Performance is the primary lens into frame composition, memory, and scripting costs. Pair it with a scene inspection tool to audit materials, geometries, and draw counts. Keep regression tests for budgets (draw calls, texture bytes, and memory) and run them as part of CI. Track Lighthouse and PageSpeed scores for load-time and runtime performance regressions.[^25][^19]

Table 7. Browser support and profiling tools summary
| Topic | Summary |
|---|---|
| WebGL 2.0 support | Pervasive support from all major browsers; target as baseline.[^1] |
| Capability checks | Use WebGL Report for features and limits; adapt at runtime as needed.[^2] |
| Profiling | DevTools Performance for CPU/GPU/memory; add runtime stats for ongoing monitoring.[^25] |



## Information Gaps and Assumptions

- Quantitative engine benchmarks (Ammo.js vs Cannon.js) on modern mobile hardware are not present in the sources. Recommendations are based on engine design, community guidance, and published characteristics. Teams should run targeted benches on their device matrix to validate assumptions.
- No reproducible FPS benchmarks for typical racing scenes across desktop and mobile are included; therefore, budgets and quality presets should be treated as starting points to be validated with profiling.
- Browser-by-browser WebGL 2.0 matrices are referenced but not fully extracted; this report relies on the Khronos announcement and the WebGL Report to establish the high-level baseline.
- Detailed, measured impacts of specific texture compression formats (e.g., KTX2/Basis) on model size and runtime are not present beyond tool announcements; the pipeline recommendations should be validated in your build system.



## Appendix: Source Library and Further Reading

- MDN: Building up a basic demo with Three.js. A concise primer on project setup, rendering loops, and core patterns, useful for onboarding new team members or refreshing fundamentals.[^3]
- Three.js: Raycaster API documentation. The authoritative reference for raycasting patterns beyond the camera guard use case (e.g., picking, AI line-of-sight).[^28]
- Three.js Journey: Performance Tips and Particles. Practical advice on scene efficiency and scalable VFX for racing games.[^21][^18]
- echo3D: Complete Guide to Optimizing 3D Models for the Web. A focused guide to web delivery, compression, and LOD practices for glTF/GLB pipelines.[^4]
- Khronos: glTF-Compressor tool. Tools and pipelines for optimizing assets and reducing load times.[^13]



## References

[^1]: Khronos Group. “WebGL 2 Achieves Pervasive Support from All Major Web Browsers.” https://www.khronos.org/blog/webgl-2-achieves-pervasive-support-from-all-major-web-browsers  
[^2]: WebGL Report. “This browser supports WebGL 2.” https://webglreport.com/?v=2  
[^3]: MDN Web Docs. “Building up a basic demo with Three.js.” https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_Three.js  
[^4]: echo3D. “How to Optimize 3D Models for the Web: The Complete Guide.” https://medium.com/echo3d/how-to-optimize-3d-models-for-the-web-the-complete-guide-da4aafaa86ed  
[^5]: Thibaut Despoulain (BKcore). “HexGL, the HTML5 futuristic racing game.” https://hexgl.bkcore.com/  
[^6]: BluMagnificent. “Intro to JavaScript 3D Physics using Ammo.js and Three.js.” https://medium.com/@bluemagnificent/intro-to-javascript-3d-physics-using-ammo-js-and-three-js-dd48df81f591  
[^7]: Cannon.js (GitHub). https://github.com/schteppe/cannon.js  
[^8]: Sean Bradley (sbcode.net). “Three.js Tutorials: Physics Car.” https://sbcode.net/threejs/physics-car/  
[^9]: PlayCanvas Forum. “Why ammo.js? Cannon.js looks great!” https://forum.playcanvas.com/t/why-ammo-js-cannon-js-looks-great/971  
[^10]: three.js forum. “Preferred physics engine (cannon.js, ammo.js, DIY...).” https://discourse.threejs.org/t/preferred-physics-engine-cannon-js-ammo-js-diy/1565  
[^11]: three.js forum. “Physics in different browsers (Cannon.js).” https://discourse.threejs.org/t/physics-in-different-browsers-cannon-js/23621  
[^12]: Ammo.js (GitHub). https://github.com/kripken/ammo.js  
[^13]: Khronos Group. “Optimize 3D Assets with Khronos’ New glTF-Compressor Tool.” https://www.khronos.org/blog/optimize-3d-assets-with-khronos-new-gltf-compressor-tool  
[^14]: three.js.org. “webgl materials car.” https://threejs.org/examples/webgl_materials_car.html  
[^15]: three.js forum. “My Racing Game - Cannon physics (Showcase).” https://discourse.threejs.org/t/my-racing-game-cannon-physics/60865  
[^16]: Alexander Parks. “Create a Simple Racing Game With Threejs.” https://byte-explorer.medium.com/create-a-simple-racing-game-with-threejs-472edcd14e85  
[^17]: Sean Bradley (sbcode.net). “Raycaster Collision Detection - Three.js Tutorials.” https://sbcode.net/threejs/raycaster2/  
[^18]: Three.js Journey. “Particles.” https://threejs-journey.com/lessons/particles  
[^19]: PixelFreeStudio. “How to Optimize WebGL for High-Performance 3D Graphics.” https://blog.pixelfreestudio.com/how-to-optimize-webgl-for-high-performance-3d-graphics/  
[^20]: GameDev.js. “Best practices of optimizing game performance with WebGL.” https://gamedevjs.com/articles/best-practices-of-optimizing-game-performance-with-webgl/  
[^21]: Three.js Journey. “Performance tips.” https://threejs-journey.com/lessons/performance-tips  
[^22]: Dido F. “Optimizing Three.js: 4 Key Techniques.” https://dev.to/didof/optimizing-threejs-4-key-techniques-4lad  
[^23]: MDN Web Docs. “WebGL: 2D and 3D graphics for the web.” https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API  
[^24]: MDN Web Docs. “PWA Tutorials: Loading (js13kGames).” https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Tutorials/js13kGames/Loading  
[^25]: Chrome DevTools Documentation. https://developer.chrome.com/docs/devtools  
[^26]: Wawasensei. “wawa-vfx: Open-Source Particle System for React Three Fiber.” https://wawasensei.dev/blog/wawa-vfx-open-source-particle-system-for-react-three-fiber-projects  
[^27]: Can I use. “WebGL 2.0.” https://caniuse.com/webgl2  
[^28]: three.js docs. “Raycaster.” https://threejs.org/docs/#api/en/core/Raycaster