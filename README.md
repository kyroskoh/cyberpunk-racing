# Cyberpunk Racing - Neon Speed

A futuristic 3D racing game built with Three.js, featuring neon aesthetics, procedural track generation, and arcade-style physics.

**Created by:** [Kyros Koh](https://github.com/kyroskoh)

![Cyberpunk Racing](https://img.shields.io/badge/Status-In%20Development-blue)
![Three.js](https://img.shields.io/badge/Three.js-0.150.0-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Now-brightgreen)](https://kyroskoh.github.io/cyberpunk-racing/)

## 🎮 Live Demo

**[👉 Play the game now!](https://kyroskoh.github.io/cyberpunk-racing/)** - Experience the cyberpunk racing game directly in your browser. No installation required!

## 🎮 Features

- **3D Racing Experience**: Immersive third-person racing with smooth camera following
- **Procedural Track Generation**: Curved tracks generated using Catmull-Rom splines with elevation variation
- **Cyberpunk Aesthetics**: Neon lighting, glowing edges, and futuristic cityscape environment
- **Arcade Physics**: Responsive car controls with speed boost mechanics and handbrake drifting
- **Lap System**: Complete 3 laps to finish the race with lap time tracking
- **HUD Display**: Real-time speed, lap time, total time, and boost meter
- **Checkpoint System**: Visual checkpoints to track progress around the track
- **Boost Pickups**: Collect magenta rings to restore boost energy
- **Handbrake Drifting**: Use spacebar for tight turns and drifts
- **Building Collisions**: Buildings collapse when hit at high speeds
- **Particle Effects**: Speed boost visual effects with particle system
- **Track Elevation**: Car follows track slopes and elevation changes
- **Responsive Design**: Works on desktop and mobile devices

## 🎯 Gameplay

Race through a neon-lit cyberpunk track, complete 3 laps as fast as possible, and avoid hitting the track boundaries. Collect speed boost pickups and use your boost strategically to achieve the best lap times.

## 🕹️ Controls

| Key | Action |
|-----|--------|
| `W` or `↑` | Accelerate |
| `S` or `↓` | Brake/Reverse |
| `A` or `←` | Turn Left |
| `D` or `→` | Turn Right |
| `SPACE` | Handbrake (Drift) |
| `SHIFT` | Speed Boost |
| `R` | Reset Car Position |

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- No installation required - runs entirely in the browser!

### Running the Game

#### Option 1: Play Online (GitHub Pages)
The game is automatically deployed to GitHub Pages. 

**[🎮 Live Demo - Play Now](https://kyroskoh.github.io/cyberpunk-racing/)**

Visit the live version at: **https://kyroskoh.github.io/cyberpunk-racing/**

#### Option 2: Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/kyroskoh/cyberpunk-racing.git
   cd cyberpunk-racing
   ```

2. Open `index.html` in your web browser:
   - Double-click the file, or
   - Use a local web server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
   - Navigate to `http://localhost:8000` in your browser

3. Click "START RACE" to begin!

## 🛠️ Technologies Used

- **Three.js** (v0.150.0) - 3D graphics rendering
- **HTML5 Canvas** - Game rendering surface
- **CSS3** - Styling and neon effects
- **Vanilla JavaScript** - Game logic and physics

## 📁 Project Structure

```
cyberpunk-racing/
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions workflow for Pages deployment
├── index.html              # Main game file (HTML, CSS, JavaScript)
├── README.md               # Project documentation
└── docs/                   # Technical documentation
    ├── 2d_procedural_track_generation_technical_guide.md
    ├── 3d_web_technologies.md
    ├── curved_paths_technical_analysis.md
    ├── cyberpunk_assets.md
    ├── racing_physics.md
    ├── research_plan_3d_web_technologies.md
    ├── research_plan_cyberpunk_assets.md
    ├── research_plan_racing_physics.md
    ├── research_plan_track_generation.md
    └── track_generation.md
```

## 🚀 Deployment

This project uses GitHub Actions to automatically deploy to GitHub Pages. The workflow triggers on:
- Pushes to `main` or `master` branch
- Manual workflow dispatch

To enable GitHub Pages:
1. Go to your repository Settings → Pages
2. Under "Source", select "GitHub Actions"
3. The workflow will automatically deploy on the next push

The game will be available at: `https://kyroskoh.github.io/cyberpunk-racing/`

## 🎨 Game Features Details

### Car Physics
- Maximum speed: 120 km/h (normal), 180 km/h (boost)
- Realistic acceleration and deceleration
- Smooth braking system that stops before reversing
- Speed-based steering responsiveness
- Handbrake system for drifting (reduced friction, increased steering)
- Friction and momentum simulation
- Track elevation following

### Track System
- Procedurally generated curved tracks
- Dynamic elevation changes (car follows track slopes)
- Neon edge lighting (cyan and magenta)
- Track boundary collision detection with generous buffer
- Boost pickup rings placed along the track
- Checkpoints for lap tracking

### Visual Effects
- Neon glow effects on UI elements
- Particle system for boost effects
- Dynamic lighting with point lights
- Fog effects for atmosphere
- Pulsing checkpoint animations
- Rotating and floating boost pickup rings
- Building collapse animations (tilt, shrink, fade)
- Speed-based camera effects

### Environment
- Cyberpunk cityscape with floating buildings
- Neon-accented structures
- Atmospheric sky dome
- Multiple light sources for depth
- Destructible buildings (collapse on high-speed impact)
- Procedurally placed buildings around the track

## ✨ Recent Improvements

### Version 1.1.0
- ✅ Added handbrake system (SPACE key) for drifting
- ✅ Implemented boost pickup rings that restore boost energy
- ✅ Added building collision detection and collapse animations
- ✅ Improved braking system (smooth stop before reverse)
- ✅ Enhanced track elevation following
- ✅ Fixed steering sensitivity and responsiveness
- ✅ Improved collision detection with larger buffer zones
- ✅ Added visual feedback for boost pickups (rotation, pulse, float)

### Version 1.0.0
- ✅ Initial release with core racing mechanics
- ✅ Procedural track generation
- ✅ Basic car physics and controls
- ✅ Checkpoint and lap system
- ✅ HUD and UI elements

## 🔮 Future Enhancements

### Gameplay Features
- [ ] Multiple track layouts and themes
- [ ] Time trial mode with ghost cars
- [ ] Race mode with AI opponents
- [ ] Drift challenge mode
- [ ] Obstacle course mode
- [ ] Power-up system (speed, shield, magnet)
- [ ] Nitro boost with limited charges
- [ ] Combo system for drift chains
- [ ] Stunt system (jumps, flips, tricks)

### Multiplayer & Social
- [ ] Online multiplayer racing (real-time)
- [ ] Local split-screen multiplayer
- [ ] Leaderboard system (local and global)
- [ ] Replay system with sharing
- [ ] Ghost racing (race against best times)
- [ ] Tournament mode
- [ ] Social features (friends, challenges)

### Customization
- [ ] Car customization (colors, decals, body kits)
- [ ] Track editor for custom tracks
- [ ] Customizable HUD layout
- [ ] Multiple car models
- [ ] Performance tuning (speed, handling, drift)
- [ ] Visual customization (neon colors, effects)

### Audio & Visual
- [ ] Sound effects (engine, boost, collisions, drift)
- [ ] Background music with cyberpunk soundtrack
- [ ] Dynamic music that responds to speed
- [ ] More particle effects (exhaust, sparks, debris)
- [ ] Screen shake and camera effects
- [ ] Post-processing effects (bloom, motion blur)
- [ ] Weather effects (rain, fog, neon rain)
- [ ] Day/night cycle
- [ ] Improved building destruction effects

### Technical Improvements
- [ ] Performance optimizations (LOD, culling)
- [ ] Mobile touch controls optimization
- [ ] Gamepad/controller support
- [ ] VR support (experimental)
- [ ] WebGL 2.0 enhancements
- [ ] Physics engine improvements
- [ ] Better collision detection (mesh-based)
- [ ] Procedural building generation
- [ ] Level-of-detail (LOD) system
- [ ] Asset loading optimization

### UI/UX Enhancements
- [ ] Pause menu with settings
- [ ] Graphics quality settings
- [ ] Control remapping
- [ ] Tutorial system
- [ ] Achievement system
- [ ] Statistics tracking
- [ ] Race results screen with replays
- [ ] Better mobile UI scaling
- [ ] Accessibility options

### Advanced Features
- [ ] Procedural track generation improvements
- [ ] Dynamic difficulty adjustment
- [ ] AI behavior improvements
- [ ] Advanced physics (suspension, weight transfer)
- [ ] Damage system (visual and mechanical)
- [ ] Fuel/energy management
- [ ] Tire wear system
- [ ] Weather affecting physics
- [ ] Dynamic track conditions

## 📝 Development Notes

The game uses a custom physics system with arcade-style handling. The track is generated procedurally using Catmull-Rom splines for smooth curves. The car physics are tuned for responsive, fun gameplay rather than realistic simulation.

### Technical Architecture
- **Physics**: Custom arcade-style physics with speed-based steering
- **Rendering**: Three.js WebGL renderer with optimized draw calls
- **Collision**: Distance-based collision detection with track boundaries
- **Animation**: Frame-based animation loop with deltaTime calculations
- **State Management**: Simple state machine (start, loading, playing, paused)

### Performance Considerations
- Particle systems are pooled and reused
- Buildings use instanced rendering where possible
- Track geometry is optimized with indexed buffers
- Collision detection uses spatial optimizations
- DeltaTime capping prevents physics issues at low FPS

### Known Limitations
- Single-threaded JavaScript execution
- No advanced physics engine (custom implementation)
- Limited to browser performance constraints
- Mobile devices may experience lower frame rates

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Three.js community for the excellent 3D library
- Cyberpunk aesthetic inspiration from various media
- Fonts: Orbitron and Doto from Google Fonts

---

**Enjoy the race! 🏁**

