# Shree Mahadev Construction — Website Project

Turnkey Architectural Engineering & Construction Website built with Next.js 15, React 19, Three.js, GSAP, and Tailwind CSS.

---

## 📂 Project Location

The complete project folder is located on your computer at:
`d:\shree-mahadev-construction`

---

## 🚀 How to Open and Run in VS Code

1. **Open VS Code**:
   - Open **Visual Studio Code**.
   - Click `File` → `Open Folder...` (or press `Ctrl + K`, `Ctrl + O`).
   - Select `d:\shree-mahadev-construction`.

2. **Run the Website**:
   - Open the integrated terminal in VS Code (`Ctrl + ~` or `Terminal` → `New Terminal`).
   - Run:
     ```bash
     npm run dev
     ```
   - Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## ✏️ How to Edit Details & Content

All company details, text, pricing rates, statistics, testimonials, contact placeholders, and service details are centralized in **one single configuration file**:

👉 **`src/lib/config.ts`**

### What you can edit in `src/lib/config.ts`:
- **Phone Number**: Update `phone` and `whatsapp`.
- **Email Address**: Update `email`.
- **Office Address**: Update `address`.
- **Pricing & Rates**: Update `pricingStartingFrom` and category rates.
- **Statistics**: Update `projectCount`, `yearsExperience`, `homesDelivered`, `onTimeRate`.
- **Services & CAD Deliverables**: Customize service titles, descriptions, and list items.
- **House Design Catalogue**: Change design names, plot sizes, bedroom counts, and descriptions.
- **Client Testimonials**: Edit client quotes, names, and project locations.
- **FAQ Items**: Add or edit questions and answers.

---

## 🖼️ How to Change Photos & Media

- **Images**: Located in `public/images/`. Add your real project photos here and update the file paths in `src/lib/config.ts` or component files.
- **Hero Video**: Located at `public/videos/construction_scrub.mp4`.

---

## 🛠️ Project Command Reference

- `npm run dev` — Starts local development server on `http://localhost:3000`
- `npm run build` — Compiles production build
- `npm run start` — Runs compiled production server
- `npm run lint` — Runs ESLint code quality checks
