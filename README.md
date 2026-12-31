# 💈 Samarkand Barber

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A premium, single-page barbershop website: a full-screen hero slider, services with prices in UZS, the team, a rotating photo gallery with a lightbox, a contact form with validation and a light/dark theme that remembers your choice. Pure HTML, CSS and vanilla JavaScript, no build step and no dependencies.

![Samarkand Barber home page](screenshots/desktop-hero.png)

## 📑 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🎞️ **Hero slider:** four full-screen photos that change every 4 seconds, with clickable dots.
- ℹ️ **About section:** a short story with a photo that cross-fades between three pictures.
- ✂️ **Services:** haircut, beard trim, facial massage and hair colouring, each with a price in UZS.
- 👨‍🦱 **Team:** cards for three barbers with a photo, name and role.
- 🖼️ **Gallery:** six photos that rotate every 5 seconds; click one to open it full size, close with ✕, a click outside or `Esc`.
- 📝 **Contact form:** checks that every field is filled and that the phone number is valid (spaces, dashes and brackets are allowed), then thanks the visitor by name.
- 🌙 **Light / dark theme:** one click in the navbar, saved in `localStorage`.
- 📱 **Responsive:** hamburger menu on phones, a sticky navbar that darkens on scroll, smooth anchor scrolling and a back-to-top button.
- 🎬 **Scroll animations:** service and team cards fade in as they enter the screen (`IntersectionObserver`).

## 📸 Screenshots

### 🖥 Desktop

| Hero slider | Another slide |
|---|---|
| ![Hero](screenshots/desktop-hero.png) | ![Hero, third slide](screenshots/desktop-hero-slide.png) |
| **About** | **Services** |
| ![About](screenshots/desktop-about.png) | ![Services](screenshots/desktop-services.png) |
| **Team** | **Gallery** |
| ![Team](screenshots/desktop-team.png) | ![Gallery](screenshots/desktop-gallery.png) |
| **Gallery lightbox** | **Contact form** |
| ![Lightbox](screenshots/desktop-gallery-modal.png) | ![Contact](screenshots/desktop-contact.png) |

### 🌙 Dark mode

| Hero | Services | Team |
|---|---|---|
| ![Dark hero](screenshots/desktop-dark-hero.png) | ![Dark services](screenshots/desktop-dark-services.png) | ![Dark team](screenshots/desktop-dark-team.png) |

### 📱 Mobile (390 px)

| Home | Menu | About | Services |
|---|---|---|---|
| ![Mobile home](screenshots/mobile-hero.png) | ![Mobile menu](screenshots/mobile-menu.png) | ![Mobile about](screenshots/mobile-about.png) | ![Mobile services](screenshots/mobile-services.png) |
| **Team** | **Gallery** | **Contact** | **Dark mode** |
| ![Mobile team](screenshots/mobile-team.png) | ![Mobile gallery](screenshots/mobile-gallery.png) | ![Mobile contact](screenshots/mobile-contact.png) | ![Mobile dark](screenshots/mobile-dark-services.png) |

<details>
<summary>📜 Full page</summary>

![Full page](screenshots/desktop-full.png)

</details>

## 🧭 How to Use

1. 🧭 Use the navbar (or the ☰ menu on a phone) to jump to **About**, **Services**, **Team**, **Gallery** or **Contact**.
2. 🎞️ Click a dot under the hero to pick a slide; the auto-play restarts from there.
3. 🖼️ Click any gallery photo to see it full size.
4. 📝 Fill in your name, phone and message and press **Send**. The form is a front-end demo: nothing is sent to a server.
5. 🌙 Press the moon / sun button to switch the theme.

## 🚀 Getting Started

No installation is needed. Clone the repo and open `index.html`:

```bash
git clone https://github.com/Iqbolshoh/html-samarkand-barber.git
cd html-samarkand-barber
```

Or serve it locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

> 🌐 Photos come from Unsplash and icons from the Font Awesome CDN, so an internet connection is needed for images and icons.

## 🗂 Structure

```
html-samarkand-barber/
├── index.html        # Page markup: navbar, hero, about, services, team, gallery, contact, footer
├── assets/
│   ├── style.css     # Layout, light/dark theme variables, animations, responsive rules
│   └── script.js     # Slider, gallery + lightbox, theme toggle, menu, form validation
├── screenshots/      # Images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections.
- 🎨 **CSS3:** custom properties for theming, Flexbox and Grid, transitions, media queries.
- ⚡ **Vanilla JavaScript:** DOM, `localStorage`, `IntersectionObserver`, no frameworks.
- 🔣 **Font Awesome 6:** icons.
- 📷 **Unsplash:** photos.

## 🤝 Contributing

Ideas and pull requests are welcome:

1. 🍴 Fork the repo.
2. 🌿 Create a branch: `git checkout -b feature/online-booking`.
3. 💾 Commit your changes: `git commit -m "feat: add online booking"`.
4. 🚀 Push and open a pull request.

💡 Some ideas: a real booking backend (time slots per barber), a Telegram notification for new requests, an Uzbek/Russian language switch, a price list with filters, Google Maps on the contact section.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 📬 Connect with Me

<p align="center">
  <a href="https://iqbolshoh.uz"><img src="https://img.shields.io/badge/Website-iqbolshoh.uz-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website"></a>
  <a href="mailto:iilhomjonov777@gmail.com"><img src="https://img.shields.io/badge/Email-iilhomjonov777@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/iqbolshoh"><img src="https://img.shields.io/badge/GitHub-iqbolshoh-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://linkedin.com/in/iqbolshoh"><img src="https://img.shields.io/badge/LinkedIn-iqbolshoh-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/+998997799333"><img src="https://img.shields.io/badge/Telegram-+998997799333-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://wa.me/998997799333"><img src="https://img.shields.io/badge/WhatsApp-+998997799333-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="https://instagram.com/iqbolshoh.dev"><img src="https://img.shields.io/badge/Instagram-iqbolshoh.dev-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/iqbolshoh_dev"><img src="https://img.shields.io/badge/X-iqbolshoh__dev-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.youtube.com/@iqbolshoh_dev"><img src="https://img.shields.io/badge/YouTube-iqbolshoh__dev-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>
