# 📱 Samsung Galaxy Website Mockup

A responsive HTML + CSS mockup that displays any website inside a realistic **Samsung Galaxy phone frame** — complete with a sleek hole-punch camera, curved glass effect, metallic edges, and floating animation.

This is ideal for **showcasing your mobile website** (such as a Vite or React app running on `http://localhost:5173/`) inside a clean, presentation-ready phone view.

---

## 🌐 Preview

The mockup renders your site inside a Galaxy-style frame:

- ✅ Realistic metallic phone body  
- ✅ Centered hole-punch camera  
- ✅ Slight curved edge illusion  
- ✅ Hidden scrollbars for a clean look  
- ✅ Optional floating animation  

---

## 🚀 How to Use

1. **Copy or clone this project** into any folder.
2. Start your local development server (for example, Vite runs at `http://localhost:5173/`).
3. Open the file `galaxy-preview.html` in your browser.
4. Your site will appear inside the Samsung Galaxy mockup.

> 💡 If you deploy your site, replace the iframe URL (`http://localhost:5173/`) with your live domain.

---

## ⚙️ Optional Vite Setup

If you’re using Vite and the mockup doesn’t load (blank iframe or “refused to connect”),  
add this to your **vite.config.js** to allow embedding:

```js
export default {
  server: {
    headers: {
      'X-Frame-Options': 'ALLOWALL',
    },
  },
};
Then restart your dev server.

🎨 Customization
Option	Description
Frame size	Change .galaxy width/height for different phone models
Color theme	Adjust the gradient background or rim colors
Animation	Remove or modify the float keyframes to stop the hover effect
Scrollbars	Hidden by default — remove overflow: hidden in CSS to allow scrolling

🧰 Tech Stack
HTML5

CSS3 (no JavaScript needed)

Works in all modern browsers (Chrome, Edge, Firefox, Safari)

📸 Perfect For
UI/UX portfolios

Client previews

Marketing and landing pages

Demo videos or presentations

Author: [Your Name]
License: MIT

yaml
Copy code

---

Would you like me to give you a short **project title + tagline** you can use on GitHub or a portfolio card