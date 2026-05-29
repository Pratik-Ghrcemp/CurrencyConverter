# Currency Converter

A clean, responsive currency converter built with HTML, CSS, and JavaScript. It converts currencies using live exchange-rate data and includes country flags, a swap button, and a light/dark theme toggle.

![Currency Converter Preview](assets/images/image.png)

## Author

**Pratik Shelar**

## Features

- Live currency conversion
- From/to currency swap button
- Light and dark mode toggle
- Responsive design for mobile and desktop
- Country flags for selected currencies
- Loading and error states for rate requests
- Professional project folder structure

## Project Structure

```text
CurrencyConverter/
|-- assets/
|   |-- css/
|   |   `-- style.css
|   |-- images/
|   |   `-- image.png
|   `-- js/
|       |-- app.js
|       `-- country-list.js
|-- index.html
|-- README.md
`-- .gitignore
```

## App Flow Graph

```mermaid
flowchart TD
    A[User enters amount] --> B[Select from currency]
    B --> C[Select to currency]
    C --> D[Click Get Exchange Rate]
    D --> E[Fetch latest currency data]
    E --> F[Calculate converted amount]
    F --> G[Show result on screen]
    C --> H[Swap currencies]
    H --> E
    A --> I[Toggle light or dark mode]
```

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML | Page structure |
| CSS | Styling, responsive layout, dark mode |
| JavaScript | Currency logic, API call, interactions |
| Currency API | Live exchange-rate data |

## How to Run

Open `index.html` in your browser.

## Upload to GitHub

```bash
git add .
git commit -m "Add professional project structure"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```
