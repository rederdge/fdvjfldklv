# ⚽ Soccer Cleats Selection

> **AI-Powered Football Boot Recommendation System**

A smart, interactive web application that helps football players find the perfect cleats based on their foot measurements, playing surface, and budget. Powered by Google Gemini AI for intelligent recommendations.

---

## ✨ Features

### 🤖 **AI-Powered Recommendations**
- Utilizes Google Gemini API with real-time web search capabilities
- Provides personalized boot suggestions based on multiple criteria
- Intelligent analysis of foot characteristics and playing conditions

### 📊 **Smart Selection Calculator**
Enter your details to get tailored recommendations:
- **Foot Length** (cm)
- **Foot Width** (Narrow/Medium/Wide)
- **Foot Arch Height** (Low/Medium/High)
- **Playing Surface** (FG/SG/AG/TF/MG/IC)
- **Budget Range** (€100 / €300 / €300+)

### 📏 **Interactive Size Charts**
Comprehensive size conversion tables for major brands:
- ✅ Adidas
- ✅ Nike
- ✅ Joma
- ✅ Puma

### 📚 **Expert Tips & Guides**
- How to measure your foot correctly
- Choosing boots for different surfaces
- Shoe care and maintenance tips

### 🎨 **Modern, Responsive Design**
- Beautiful UI built with Tailwind CSS
- Smooth animations and transitions
- Fully responsive (desktop, tablet, mobile)
- Video background hero section

---

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Google Gemini API key ([Get one here](https://ai.google.dev/))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rederdge/Cleats-Selections.git
   cd Cleats-Selections
   ```

2. **Configure API Key**
   
   Open `index.html` and replace the API key on line 137:
   ```javascript
   const apiKey = "YOUR_GOOGLE_GEMINI_API_KEY_HERE";
   ```

3. **Open in Browser**
   
   Simply open `index.html` in your web browser:
   ```bash
   # Windows
   start index.html
   
   # macOS
   open index.html
   
   # Linux
   xdg-open index.html
   ```

---

## 📁 Project Structure

```
Cleats-Selections/
├── assets/
│   └── videos/
│       └── main_background.mp4    # Hero section background video
├── css/
│   └── style.css                  # Custom styles
├── index.html                     # Main application file
├── .gitignore                     # Git ignore rules
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and semantic markup |
| **CSS3** | Custom styling and animations |
| **Tailwind CSS** | Utility-first CSS framework (CDN) |
| **Vanilla JavaScript** | Interactivity and API integration |
| **Google Gemini API** | AI-powered recommendations with web search |
| **Google Fonts (Inter)** | Modern typography |

---

## 🎯 How to Use

### Method 1: Quick Search
1. Enter a specific boot model in the search bar (e.g., "Nike Mercurial Vapor 15")
2. Click **Find** or press Enter
3. View AI-generated recommendations with direct purchase links

### Method 2: Smart Calculator
1. Scroll to the **Cleats Selection Calculator** section
2. Fill in your foot measurements and preferences
3. Click **Pick up** to get personalized recommendations
4. Browse results with detailed descriptions and buy links

### Additional Features
- **Size Charts**: Click on brand tabs to view conversion tables
- **Tips Section**: Read expert advice on measurement, selection, and care
- **About Section**: Learn about the project and contact information

---

## 🔑 API Configuration

This project uses the **Google Gemini API** for intelligent recommendations.

### Getting Your API Key

1. Visit [Google AI Studio](https://ai.google.dev/)
2. Sign in with your Google account
3. Create a new API key
4. Copy the key and paste it into `index.html` (line 137)

### Important Security Note

> ⚠️ **Warning**: The current implementation exposes the API key in client-side code. For production use, consider:
> - Implementing a backend proxy to hide the API key
> - Using environment variables
> - Setting up API key restrictions in Google Cloud Console

---

## 🌐 Surface Type Guide

| Code | Full Name | Best For |
|------|-----------|----------|
| **FG** | Firm Ground | Natural grass, dry conditions |
| **SG** | Soft Ground | Wet, muddy grass |
| **AG** | Artificial Grass | Modern artificial turf |
| **TF** | Turf | Old-gen artificial fields, hard surfaces |
| **MG** | Multi-Ground | Universal, various surfaces |
| **IC/IN/IT** | Indoor | Futsal, indoor courts |

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions
- Add more brand size charts
- Implement backend API proxy for security
- Add multi-language support
- Create a mobile app version
- Improve AI prompt engineering for better recommendations

---

## 📧 Contact

**Ivan Kovchikov**

- 📧 Email: [kovchikovana@gmail.com](mailto:kovchikovana@gmail.com)
- 💬 Telegram: [@ivan_ggo](https://t.me/ivan_ggo)
- 📸 Instagram: [@ivan_kovchikov](https://www.instagram.com/ivan_kovchikov/)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Google Gemini AI** for powering the recommendation engine
- **Tailwind CSS** for the beautiful UI framework
- **11teamsports** for product links
- All football players who struggle to find the perfect cleats

---

## 💡 Project Story

This project was born from personal experience. Finding football boots that perfectly fit my foot characteristics was incredibly difficult and time-consuming. Hours of research and countless try-ons inspired me to create this tool to help others save time and find their perfect match. I hope this site makes your search easier so you can focus on what matters most - enjoying the game! ⚽

---

<div align="center">

**Made with ❤️ for football players worldwide**

⭐ Star this repo if you find it helpful!

</div>
