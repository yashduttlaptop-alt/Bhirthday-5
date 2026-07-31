# 📖 Customization Guide for abc.html (Enhanced 3D Proposal Code)

This guide is specifically for **[abc.html](file:///d:/1/abc.html)** (the enhanced proposal page with 3D envelope, Naina proposal, fireworks, confetti, and mobile responsive fixes).

---

## 📌 Line-by-Line Quick Reference for `abc.html`

| What to Edit | Line Number | Exact Code / Search Word |
| :--- | :--- | :--- |
| **Target Name** | **Line 492** | `const NAINA = "Naina";` |
| **Browser Tab Title** | **Line 6** | `<title>A Special Surprise For Naina ❤️</title>` |
| **Front Cover Heading**| **Line 451** | `<div class="intro-heading">Special Letter For Naina ❤️</div>` |
| **Front Cover Subtext**| **Line 452** | `<div class="intro-subtext">Sirf tumhare liye...</div>` |
| **Question Steps** | **Lines 494 – 515** | `const steps = [ ... ];` |
| **"No" Button Messages** | **Lines 517 – 532** | `const noMessages = [ ... ];` |
| **Proposal Quote** | **Line 651** | `"Tum wo chapter ho jiski expect nahi thi..."` |
| **Proposal Title** | **Line 653** | `<div class="proposal-title">${NAINA}, meri banogi? 💫</div>` |
| **Celebration Text** | **Lines 725 – 728** | `Pakka ho gaya! 💍` & `Best decision Naina!...` |
| **Background Pink Colors** | **Line 31** & **Line 78** | `background: linear-gradient(...)` |

---

## 🛠️ Step-by-Step Instructions for `abc.html`

### 1. How to Change the Name for `abc.html`
Open **[abc.html](file:///d:/1/abc.html)** and go to **Line 492**:
```javascript
const NAINA = "Naina";
```
- Change `"Naina"` to your person's name (e.g., `const NAINA = "Priya";`).

---

### 2. How to Edit Front Envelope Cover Text
Go to **Line 451** and **Line 452** in `abc.html`:
```html
<div class="intro-heading">Special Letter For Naina ❤️</div>
<div class="intro-subtext">Sirf tumhare liye ek chhota sa surprise...</div>
```

---

### 3. How to Edit Questions & Answer Buttons
Go to **Lines 494 to 515** in `abc.html`:

```javascript
const steps = [
  {
    title: "Ek sawaal poochu? 🙈",
    subtitle: "Kya tumhe lagta hai kuch log kismat se milte hain?",
    buttons: ["Shayad 👀", "Ho sakta hai"]
  },
  {
    title: "Dusra sawaal... 💖",
    subtitle: "In kuch mahino mein tumhe bhi kuch alag sa laga?",
    buttons: ["Bolo na...", "Haan, thoda"]
  },
  {
    title: "Sach batao Naina 🥰",
    subtitle: "Kabhi phone dekh ke bewajah smile aayi hai?",
    buttons: ["Nahi 🙈", "Guilty 😏"]
  },
  {
    title: "Ek aakhri baat...",
    subtitle: "Phir main asli baat kahunga. Ready ho?",
    buttons: ["Bolo 💕"]
  }
];
```

---

### 4. How to Edit "No" Button Teasing Messages
Go to **Lines 517 to 532** in `abc.html`:

```javascript
const noMessages = [
  "Nice try 😼",
  "Ye click nahi hoga...",
  "Ab bas bhi karo 😂",
  "Koshish achhi thi 😜",
  `${NAINA}, seriously? 🙄`,
  "Main bhaag raha hoon! 🏃‍♂️",
  "Itni jaldi haar mat maano 😏",
  "Button pakadke dikha 🐇",
  "Hint: Upar wala button daba do 💕",
  "Jab tak haan nahi bolti, main bhaagunga 😤",
  "Thak gayi? Seedha haan bol do 😂",
  "Main chhota hota ja raha hoon... 🫠",
  `${NAINA} please, upar wala daba do 🥺`,
  "Maan jao na... 💕"
];
```

---

### 5. How to Edit Celebration Screen (After YES)
Go to **Lines 725 to 728** in `abc.html`:

```javascript
contentDiv.innerHTML = `
  <div style="font-size: 55px; animation: heartbeat 1s infinite;">🧸💖</div>
  <div class="celebrate-heading">Pakka ho gaya! 💍</div>
  <p class="celebrate-sub">
    Best decision ${NAINA}! Hamesha aise hi tumhare chehre par smile rakhne ka promise. ❤️
  </p>
`;
```

---

## 🌐 Hosting `abc.html` on GitHub Pages

1. Upload **[abc.html](file:///d:/1/abc.html)** to your GitHub repository.
2. Enable GitHub Pages under **Repository Settings → Pages** (Branch: `main`, Folder: `/ (root)`).
3. Access your page at: `https://<your-username>.github.io/<your-repo-name>/abc.html`
