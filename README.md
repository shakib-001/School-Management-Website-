# 🏫 ABC High School - Management Website

A fully responsive **School Management Website** built entirely with **vanilla HTML, CSS, and JavaScript (ES5)** — no frameworks, libraries, or backend involved. This project was developed as a group lab assignment to demonstrate practical front-end web development concepts.

## 👥 Group Members (Group No. 2 - Section H)

| Name | Student ID |
|------|-----------|
| Shakib Mozumder | 23-51600-2 |
| Yasir Arafat | 23-55352-3 |
| Tahniq Rahman Tian | 23-55347-3 |
| SM Toyhedul Islam | 23-55363-3 |

## 📄 Pages Overview

| Page | File | Key Contents |
|------|------|---------------|
| **Home** | `index.html` | Live clock & greeting, full-width banner with image swap, welcome message editor, principal's message, student counter, dynamic clubs list (add/delete) |
| **About** | `about.html` | School history, vision & mission, facilities (unordered list), academic milestones (ordered list), campus image gallery, external education-board link |
| **Admission** | `admission.html` | Student registration form with live age calculator, live name formatter, and full client-side validation |
| **Teachers** | `teachers.html` | Faculty table with photos, hover highlighting, and alternate row colors |
| **Contact** | `contact.html` | Contact details, social media links, embedded Google Map, and a "Get in Touch" message form |

## ✨ Features

### General
- Sticky navigation bar with active-page highlighting across all 5 pages
- Live digital clock, current date, and time-based greeting (Good Morning/Afternoon/Evening/Night)
- Dark / Light theme toggle that **persists across visits** using `localStorage`
- Fixed scroll-to-top button that appears after scrolling
- Fully responsive layout (CSS Grid + Flexbox with a mobile breakpoint)

### Home Page
- Dynamic school clubs list — add new clubs or delete existing ones (array `push`/`splice` + re-render)
- "Update Welcome Text" button that rewrites the welcome message via `innerHTML`
- "Change Banner Image" button that swaps the banner image dynamically

### Admission Page
- Live student-name formatter as you type (`trim()`, `toUpperCase()`, `length`)
- Live age calculator from date of birth with eligibility feedback (age ≥ 5)
- Full form validation: required fields, email format (regex), phone number length, password length (min 6), password confirmation match, and age eligibility
- Field-level error messages shown/hidden dynamically, with a success banner on valid submission

### Teachers Page
- Responsive data table with teacher photo, name, designation, department, and email
- Zebra-striped rows and a hover highlight effect

### Contact Page
- Embedded Google Map via `iframe`
- Social media links and a validated contact form

## 🛠️ Tech Stack & Concepts Demonstrated

**HTML5**
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `footer`
- Meta tags, favicon, forms with multiple input types (text, email, tel, date, password, radio, select, textarea), tables, ordered/unordered lists, `iframe`

**CSS3** (`css/style.css`)
- Selectors: universal (`*`), element, class, ID, group, and attribute selectors
- Box model: margin, padding, border, `box-sizing: border-box`
- Positioning: `sticky` (header), `relative`/`absolute` (banner overlay), `fixed` (scroll-to-top button)
- Layout: CSS Grid (`.grid-2`) and Flexbox, with a responsive media query for mobile
- Effects: hover states, `box-shadow`, `border-radius`, smooth transitions, dark-theme variant for every component

**JavaScript (ES5)**, wrapped in an IIFE module (`js/script.js`)
- Variables, arrays, and functions (`changeTheme`, `calculateAge`, `clearForm`, `showWelcome`, etc.)
- Conditional logic (`if...else`) for age eligibility and theme/greeting states
- Type casting with `Number()`
- String operations: `trim()`, `toUpperCase()`, `length`
- DOM manipulation: `getElementById`, `querySelector`, `innerHTML`, `textContent`, `style`
- Event listeners: `click`, `mouseover`/`mouseout`, `keyup`, `change`, `scroll`
- Closures used to bind the correct club index to each dynamically created "Delete" button
- `localStorage` used to persist the selected theme between page loads

## 📁 Folder Structure

```
Group No_2_23-55352-3_2355347-3_23-55363-3_23-51600-2_Section_H/
├── index.html
├── about.html
├── admission.html
├── teachers.html
├── contact.html
├── NameId.txt
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
    ├── logo.jpg / logo.png
    ├── banner.jpeg
    ├── campus1.jpg, campus2.jpg
    └── teacher1.jpeg ... teacher5.jpg
```

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/yasir-arafat-neon/School Management Website.git
   ```
2. Open the project folder and launch `index.html` directly in any modern browser — no server or build step required.

## 📌 Notes

- This is a front-end only project; there is no backend, database, or real data persistence beyond the browser's `localStorage` (used only for the theme preference).
- All form submissions are handled client-side for demonstration purposes.

## 👤 Submission

Submitted as a group lab project — Section H.
