# 🌊 Smoke Fluid - Interactive 3D Simulation

A mesmerizing interactive 3D experience built with **Next.js**, **React Three Fiber**, and **WebGL**. This project features a low-poly fantasy rune stone enveloped in a dynamic, interactive smoke/fluid simulation that responds to user interaction.

<img width="1920" height="1080" alt="Screenshot 2026-04-21 153438" src="https://github.com/user-attachments/assets/018c08ce-82ee-41e2-a272-b5988364f017" />


![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

---

## ✨ Features

- 🌀 **Dynamic Fluid Simulation**: High-performance WebGL fluid/smoke effects using `@whatisjery/react-fluid-distortion`.
- 🗿 **3D Scene Integration**: A beautifully rendered low-poly rune stone model integrated into a fluidic environment.
- 🎨 **Modern UI**: Sleek, minimalist overlay built with Tailwind CSS.
- ⚡ **Next.js Power**: Optimized performance with Next.js 15+ and React 19.
- 🎮 **Interactive Experience**: Mesmerizing visual feedback as the fluid interacts with the scene.
- 🌈 **Post-Processing**: Enhanced visuals using `@react-three/postprocessing`.

---

## 🚀 Tech Stack

- **Framework**: [Next.js](https://nextjs.org/)
- **3D Library**: [Three.js](https://threejs.org/)
- **React Bridge**: [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber/)
- **Helpers**: [@react-three/drei](https://docs.pmnd.rs/drei/)
- **Fluid Effect**: [@whatisjery/react-fluid-distortion](https://github.com/whatisjery/react-fluid-distortion)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)

---

## 🛠️ Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm / yarn / pnpm

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/fluid-shader.git
   cd fluid-shader
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open the project:**
   Navigate to [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```text
├── public/
│   └── model/           # 3D Assets (GLB files)
├── src/
│   ├── app/
│   │   ├── layout.js    # Root layout and fonts
│   │   ├── page.js      # Main page component & UI overlay
│   │   └── globals.css  # Global styles & Tailwind directives
│   └── components/
│       └── Stone.jsx    # Core WebGL Canvas and Fluid logic
├── package.json         # Project dependencies and scripts
└── next.config.mjs      # Next.js configuration
```

---

## 🧩 Key Components

### `Stone.jsx`
The heart of the application. It initializes the `Canvas`, loads the 3D model using `useGLTF`, and applies the `Fluid` distortion effect.

```javascript
<EffectComposer>
    <Fluid fluidColor='#1b1b1b' curl={30} />
</EffectComposer>
```

---

## 🤝 Credits

- **Fluid Simulation Hook**: Inspired by and built using [react-fluid-distortion](https://github.com/whatisjery/react-fluid-distortion) by `@whatisjery`.
- **3D Model**: Low-poly Fantasy Rune Stone (check `public/model` for attribution).

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ for WebGL Enthusiasts</p>
