# 🦷 Orthofx Header & Hero Section Clone

A responsive clone of the Orthofx website’s header and hero section, built with **Next.js**, **Tailwind CSS**, and **shadcn/ui**.

---

## 📚 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributors](#contributors)
- [License](#license)

---

## ✨ Features

- **Next.js 14** — Modern React framework with SSR and API routes
- **Tailwind CSS** — Utility-first, fully responsive design
- **shadcn/ui** — Accessible, customizable React components
- **Fully Responsive** — Works seamlessly on all devices
- **Clean & Maintainable** — Organized structure and reusable code

---

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/orthofx-header-hero-clone.git
   cd orthofx-header-hero-clone
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser:**  
   Visit [http://localhost:3000](http://localhost:3000)

---

## 🚀 Usage

- Edit `Header.tsx` and `HeroSection.tsx` in the `components/` directory.
- Use Tailwind CSS utility classes to adjust styles and breakpoints.
- Customize shadcn/ui components using props and Tailwind overrides.
- Place custom images and assets inside the `public/` directory.

---

## 📦 Dependencies

- [Next.js](https://nextjs.org/) — React framework for SSR
- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS framework
- [shadcn/ui](https://ui.shadcn.com/) — Accessible React components
- TypeScript (optional, recommended)

---

## 🛠️ Configuration

- **Tailwind CSS:**  
  Edit `tailwind.config.js` to customize themes, colors, and breakpoints.
- **shadcn/ui:**  
  See the `components/` folder for usage examples.
- **Assets:**  
  Place images in the `public/` directory for static serving.

---

## 🗂️ Project Structure

```
.
├── components/
│   ├── Header.tsx
│   ├── HeroSection.tsx
├── pages/
│   ├── index.tsx
├── public/
│   ├── logo.png
│   ├── hero-bg.jpg
├── styles/
│   ├── globals.css
├── tailwind.config.js
```

---

## 🐞 Troubleshooting

- **Next.js issues:**  
  Check your version with `next -v`.
- **Tailwind not applying:**  
  Ensure `globals.css` includes Tailwind directives.
- **shadcn/ui not rendering:**  
  Verify correct imports and props.

---

## 👥 Contributors

Made with ❤️ by **Your Name**.  
Contributions are welcome!

---

## 📜 License

This project is licensed under the MIT License.
