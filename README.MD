# ⏰ Analog Clock

A modern and visually appealing **Analog Clock** built using **HTML, CSS, and JavaScript**.  
The clock displays the current time in real-time with smooth hand rotations for hours, minutes, and seconds.

🔗 **Live Demo:** https://987193.github.io/Analog-Clock/

---

## 🚀 Features

- Real-time analog clock
- Smooth rotation of hour, minute, and second hands
- Accurate time calculation using JavaScript `Date` object
- Clean and minimal UI
- Fully responsive design
- Pure JavaScript (no libraries)

---

## 🛠️ Tech Stack

- **HTML5**
- **CSS3**
- **JavaScript (ES6+)**


---

## ✨ How It Works

- JavaScript fetches the current system time every second
- Rotation angles are calculated for:
  - Hour hand → `30 * hours + minutes / 2`
  - Minute hand → `6 * minutes`
  - Second hand → `6 * seconds`
- CSS transforms rotate the clock hands smoothly
- `setInterval()` updates the clock every second

---

## 📦 How to Run Locally

1. Clone the repository
2. Open `index.html` in any modern browser  
(No additional setup required)

---

## 📜 License

This project is free to use, modify, and share.

---


