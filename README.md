# Khaled Korayem — Portfolio Website
Web Development Project | Dr. Marwa Alazab

---

## How to Open in VS Code

### Step 1 — Open the folder
1. Unzip the downloaded file `khaled_portfolio_uni.zip`
2. Open **VS Code**
3. Go to **File → Open Folder...**
4. Select the `portfolio` folder
5. Click **Open**

---

### Step 2 — Install Live Server (first time only)
1. In VS Code, click the **Extensions** icon on the left sidebar (or press `Ctrl+Shift+X`)
2. Search for **Live Server** by Ritwick Dey
3. Click **Install**

VS Code will also suggest all recommended extensions automatically
when you open the folder — click **Install All** on the popup.

---

### Step 3 — Run the website
**Option A — Right-click method:**
1. In the Explorer panel, right-click `index.html`
2. Select **"Open with Live Server"**
3. Your browser opens at `http://127.0.0.1:5500`

**Option B — Status bar method:**
1. Look at the bottom-right of VS Code
2. Click **"Go Live"**
3. Your browser opens automatically

---

## Folder Structure

```
portfolio/
├── .vscode/
│   ├── settings.json       ← VS Code + Live Server config
│   └── extensions.json     ← Recommended extensions
├── css/
│   └── style.css           ← External stylesheet (Section 03)
├── images/                 ← Place your images here
├── pages/
│   ├── about.html
│   ├── services.html
│   └── contact.html
├── index.html              ← Home page (open this first)
└── README.md               ← This file
```

---

## Pages
| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, tech stack, CTA |
| About | `pages/about.html` | Bio, skills, timeline, table |
| Services | `pages/services.html` | 6 services, process, certifications |
| Contact | `pages/contact.html` | Form, contact info, social links |

---

## HTML & CSS Concepts Used
Based entirely on **Section 02 (HTML)** and **Section 03 (CSS)** by Dr. Marwa Alazab.

**HTML:** `<!DOCTYPE>`, headings (h1–h4), paragraphs, `<hr>`, `<br>`, links `<a>`,
images `<img>`, favicon, unordered lists `<ul>`, ordered lists `<ol>`,
description lists `<dl>`, tables (`<table>`, `<tr>`, `<th>`, `<td>`)

**CSS:** External stylesheet, universal/element/class/ID/attribute/pseudo-class
selectors, color formats (named, hex, rgb, hsl), font properties, text properties,
background properties, box model, position & z-index, display/visibility/opacity,
media queries
