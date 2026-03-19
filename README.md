# Mandi Book 📘

A lightweight, multilingual, and responsive single-page web application designed to help agricultural traders and merchants quickly calculate mandi (market) metrics. 

## 🚀 Features

- **Real-Time Calculations:** Instantly calculates *Ek Wahan*, *Bazar Bhav*, *Bechan Galla*, and *Farak* as you type.
- **Multilingual Support:** Seamlessly switch between English, Hindi, Marathi, and Urdu (including RTL support for Urdu).
- **Smart Number Formatting:** Automatically formats inputs and results using the Indian Number System (e.g., 1,50,000) while typing.
- **Animated Results:** Smooth counting animations when results update.
- **WhatsApp Integration:** Share your calculated summaries directly to WhatsApp with a single click.
- **Mobile-Optimized:** Clean, responsive UI that works perfectly on desktop and mobile devices.
- **Zero Dependencies:** Built entirely with plain HTML, CSS, and Vanilla JavaScript. No frameworks or external libraries required.

## 🧮 How It Works

Enter the following **Input Details**:
1. **Khandi (₹):** Total price.
2. **Dharan (Kg):** Weight.
3. **Bechan Bhav (₹):** Selling price.

The app automatically computes the following **Calculation Results**:
- **Ek Wahan (₹)** = Khandi / 20
- **Bazar Bhav (₹)** = Khandi / (Dharan * 20)
- **Bechan Galla (₹)** = Bechan Bhav * Dharan
- **Farak** = Bechan Galla - Ek Wahan

*Note: Positive Farak amounts are highlighted in green, while negative amounts are highlighted in red.*

## 🛠️ Technologies Used

- **HTML5** (Structure & Semantics)
- **CSS3** (Styling, CSS Grid, Flexbox, Media Queries)
- **JavaScript (ES6+)** (DOM Manipulation, Logic, Animations, Internationalization)

## 💻 Setup & Installation

Since this project uses no build tools or external dependencies, setup is incredibly simple:

1. Clone or download this repository.
2. Open the `index.html` file directly in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Start calculating!

## 📱 WhatsApp Sharing Format

When sharing via WhatsApp, the app generates a neat text summary containing the selected language's terminology, the input values, and the calculated results (including the final Farak amount).

---