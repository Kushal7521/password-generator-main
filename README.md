# Smart Password Generator 🔐

## Overview
A sleek, fast, and fully responsive client-side web application designed to generate highly secure, randomized passwords. Built purely with HTML, CSS, and Vanilla JavaScript, this tool prioritizes user experience and local device security by ensuring no data is ever transmitted to a server. It provides immediate visual feedback on password strength and allows for rapid clipboard copying.

## Key Features
* **Customizable Complexity:** Users can dictate exact password parameters, including length (4 to 32 characters) and specific character sets (Uppercase, Lowercase, Numbers, Symbols).
* **Real-Time Strength Evaluation:** Implements a dynamic scoring system that evaluates the generated string and categorizes it as Weak, Medium, or Strong.
* **One-Click Clipboard Integration:** Utilizes the modern web Clipboard API to let users instantly copy their new password without manual highlighting.
* **Modern UI/UX:** Features a clean, centered interface with a CSS linear-gradient background, hover transitions, and intuitive input controls.

## Tech Stack
* **HTML5:** Semantic structure and accessible input forms.
* **CSS3:** Flexbox layout, border-box sizing, and responsive styling.
* **Vanilla JavaScript (ES6+):** Core application logic, DOM manipulation, and event handling.

## Under the Hood
This project demonstrates several fundamental JavaScript concepts:
* **Algorithmic Randomization:** Uses `Math.random()` and `Math.floor()` combined with concatenated string arrays to securely pick random characters based on user-selected boolean values.
* **Regular Expressions (Regex):** The `checkStrength()` function utilizes regex patterns (e.g., `/[A-Z]/`, `/[!@#$%^&*]/`) to parse the generated password and intelligently calculate its security score.
* **Modern Web APIs:** Moves away from the deprecated `document.execCommand('copy')` in favor of the modern, Promise-based `navigator.clipboard.writeText()` for reliable clipboard operations.

## How to Run
Since this is a purely client-side application, no build steps or local servers are required.
1. Clone the repository to your local machine.
2. Open the `index.html` file directly in any modern web browser.
3. Start generating secure passwords!
