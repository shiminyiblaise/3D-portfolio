# 3D Portfolio Website

A modern 3D portfolio app built with React, Vite, Tailwind, and animated scene components, designed for interactive personal branding and project presentation.

## 🌟 Project Overview

- **Framework**: React 18
- **Bundler**: Vite
- **Styling**: Tailwind CSS
- **3D/Canvas components**: `src/components/canvas/*` (Ball, Computers, Earth, Stars)
- **Animations**: Framer Motion + custom motion utilities
- **Assets**: `public/assets/*` (spline scenes, textures, audio)
- **Special features**: cursor effects, keyboard interaction, preloader, Easter eggs

## 📁 Repository Structure

- `src/App.jsx` — root app layout
- `src/main.jsx` — entry point (ReactDOM.render)
- `src/index.css` — global styles and Tailwind imports
- `src/components/*` — core sections (Hero, About, Works, Contact, etc.)
- `src/components/canvas/*` — 3D and scene rendering components
- `src/constants/*` — site data, skills lists, project constants
- `src/utils/*` — helper functions and custom hooks

## ✨ Key Features

- 3D hero with interactive scene
- Animated skills keyboard and projects gallery
- Smooth section transitions with scroll-based motion
- Responsive design (desktop + mobile)
- Sound feedback and cursor enhancement components
- Contact form and social links

## 🚀 Installation

1. Clone repository:
   - `git clone <repo-url>`
2. Install dependencies:
   - `cd 3d-Portfolio-Website--main`
   - `npm install`
3. Development server:
   - `npm run dev`
4. Production build:
   - `npm run build`
5. Preview build:
   - `npm run preview`

## 🧩 Development Notes

- `src/hoc/SectionWrapper.jsx` wraps sections with animation and scroll logic.
- `src/components/SkillKeyboard.jsx` provides a custom animated skill display.
- `src/utils/soundEffects.js` handles audio feedback for UI interactions.

## 📌 Customization

- Update `src/constants/index.js` and `src/constants/skills.js` to change name, title, bio, experiences, and skills.
- Add or replace 3D assets in `public/assets` and scene definitions in `src/components/canvas`.

## 📦 NPM Scripts

- `npm run dev` — start development server
- `npm run build` — build production bundle
- `npm run preview` — preview production build
- `npm run lint` — lint code (if configured)
- `npm run format` — format code (if configured)

## ✅ Contribution

1. Fork repository
2. Create a feature branch (`feature/*`)
3. Commit and push
4. Open pull request with description and test steps

## 📝 License

This project is licensed under the [MIT License](LICENSE). 

- See `LICENSE` file for full terms.
- You can change the license to Apache-2.0, GPL-3.0, or your preferred open-source license as needed.

## 📞 Contact & Social Media

- Website: https://y3-d-portfolio-bay-sigma.vercel.app
- GitHub: https://github.com/shiminyi blaise
- LinkedIn: https://linkedin.com/in/your-username
- Twitter: https://twitter.com/your-username (optional)
- Email: shiminyiblaise650@gmail.com

### 🔗 License & Contributions

By contributing, you agree to follow this project’s license terms under [MIT](LICENSE) and the repository code of conduct.

> 