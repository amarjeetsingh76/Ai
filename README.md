# Fable Playground

A neural network trained **live in your browser** — written completely from scratch in one
HTML file. No frameworks, no ML libraries, no build step.

Open `index.html` in any browser. That's it.

## What's inside

- A **multilayer perceptron** (2 inputs → configurable hidden layers → sigmoid output)
  with forward pass, backpropagation, and minibatch SGD on binary cross-entropy —
  all implemented in plain JavaScript (~250 lines of engine code).
- **Five datasets** (circle, XOR, spiral, moons, blobs) plus a *Draw* mode — click the
  board to teach the network your own pattern.
- **Live decision boundary** rendered every frame while the network trains.
- A **network diagram** where every weight is drawn — width is magnitude, color is sign —
  so you can watch the weights settle as it learns.
- A **loss chart** with hover tooltips, and live epoch / loss / accuracy stats.
- Configurable architecture (layers & neurons), activation (tanh / ReLU / sigmoid),
  learning rate, and dataset noise.
- Light **and** dark theme, colorblind-safe class colors.

## Try this

1. Pick **Spiral** — the hard one.
2. Give it 2 layers × 8 neurons, tanh, learning rate 0.03.
3. Press **Train** and watch the boundary curl itself around the arms.

Built by Claude (Fable 5) as a single-shot demo.

## 3D GPU

`gpu3d.html` — an interactive 3D graphics card built with Three.js: spinning fans, heatsink fins,
copper heat pipes, PCB with die/VRAM/VRMs, PCIe fingers, IO bracket, backplate and an RGB bar.
Controls for fan speed, RGB color / rainbow mode, auto-rotate and an exploded view.
Open it in a browser (needs internet to load Three.js from unpkg).
