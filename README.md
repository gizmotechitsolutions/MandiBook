Here is a clean and professional **README.md** file for your project **Mandi Book**.
You can copy-paste this directly into a `README.md` file.

---

# 📘 Mandi Book

**Mandi Book** is a simple, responsive web-based calculation tool designed for mandi traders to quickly calculate **Ek Wahan, Bazar Bhav, Bechan Galla, and Farak** based on mandi inputs.

The application updates calculations instantly when values change and works smoothly on both mobile and desktop screens.

---

## 🚜 Purpose

This project helps mandi users:

* Enter **Khandi** amount
* Automatically calculate all dependent values
* Change **Bechan Bhav** to instantly see **Bechan Galla** and **Farak**
* Avoid manual calculation errors

---

## 🧮 Calculation Logic

The following formulas are used:

* **Ek Wahan** = `Khandi ÷ 20`
* **Bazar Bhav** = `Khandi ÷ (Dharan × 20)`
* **Bechan Galla** = `Bechan Bhav × Dharan`
* **Farak** = `Bechan Galla − Ek Wahan`

---

## 🖥️ Technologies Used

* **HTML5** – Structure
* **CSS3** – Responsive styling
* **JavaScript (Vanilla)** – Live calculations

No external libraries or frameworks are required.

---

## 📱 Features

* Fully responsive design (mobile & desktop)
* Real-time calculation on input change
* Simple and clean UI
* Editable Bechan Bhav for instant comparison
* Visual Farak indicator (profit/loss)

---

## 📂 Project Structure

```
mandi-book/
│
├── index.html
└── README.md
```

---

## ▶️ How to Use

1. Download or clone the repository
2. Open `index.html` in any modern web browser
3. Enter:

   * **Khandi**
   * **Dharan**
   * **Bechan Bhav**
4. All other values will calculate automatically

---

## 📸 Example Input

| Field       | Value    |
| ----------- | -------- |
| Khandi      | ₹155,000 |
| Dharan      | 9        |
| Bechan Bhav | ₹840     |

---

## 🔮 Future Improvements

* Save multiple mandi entries
* Add product categories
* Export to PDF / Excel
* Multi-language support (Hindi / Gujarati)
* Convert into mobile app (PWA)

---

## 👨‍💻 Author

**Mandi Book**
Designed for practical mandi usage
Built with ❤️ using HTML, CSS & JavaScript

