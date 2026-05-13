# AGRSETU 🌾
### *Where Agrarian Hard Work Meets Financial Opportunity*

[![React](https://img.shields.io/badge/React-19-blue?logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite)](https://vitejs.dev/)
[![TensorFlow.js](https://img.shields.io/badge/AI-TensorFlow.js-FF6F00?logo=tensorflow)](https://www.tensorflow.org/js)
[![Framer Motion](https://img.shields.io/badge/Animations-Framer_Motion-black?logo=framer)](https://www.framer.com/motion/)

AGRSETU is a sophisticated, full-stack agritech ecosystem designed to solve the critical problem of **financial exclusion** in rural agriculture. By transforming "Dirt into Data," we provide farmers with a verified digital identity and banks with a high-fidelity risk assessment tool.

---

## 🌟 The Vision
In many developing economies, farmers are "credit-invisible" because their assets are physical and their income is seasonal. **AGRSETU** bridges this gap using orbital imagery, on-device machine learning, and a seamless marketplace to create a "Trust Score" that banks can finally bet on.

---

## 🛠️ Technical Powerhouse
This project isn't just a UI—it's an engineering solution built with modern web standards:

### 🧠 Edge AI & Computer Vision
- **On-Device Classification**: Utilizing **TensorFlow.js** and the **MobileNet** architecture to perform real-time crop disease detection and quality grading directly in the browser.
- **Privacy-First**: Analysis happens locally on the farmer's device, ensuring data privacy and offline capability.
- **Simulated Quality Grading**: Algorithmic moisture and size analysis based on visual feature extraction.

### 🛰️ Geo-Spatial Intelligence
- **Leaflet Integration**: Interactive farm mapping and regional productivity benchmarking.
- **Remote Sensing Data**: Future-ready hooks for satellite NDVI (Normalized Difference Vegetation Index) monitoring to verify land usage.

### 🎨 Premium Experience (UX/UI)
- **Glassmorphic Design System**: A sleek, professional interface built with vanilla CSS variables and utility classes.
- **Dynamic Interactions**: Fluid animations powered by **Framer Motion** and **CSS3 Cubic-Bezier** transitions.
- **Accessibility (Sahayak)**: A voice-first navigation paradigm designed for vernacular support (Hindi/Regional) to lower the digital entry barrier.

---

## 🚀 Key Modules

### 1. e-Mandi Marketplace
A real-time bidding platform where farmers can scan their produce. The AI classifies the crop (Wheat, Rice, Mustard) and instantly matches it with the highest bidders (e.g., Reliance Fresh, ITC) in their vicinity.

### 2. Agri-Trust Scorecard
A proprietary dashboard for lenders that aggregates:
- **Historical Yield Analytics**
- **Satellite Health Verification**
- **Community Reputation Scores**

### 3. Digital Vault
Secure storage for land titles, KCC (Kisan Credit Card) records, and harvest certificates, streamlining the loan application process from months to minutes.

---

## 📦 System Architecture
```mermaid
graph TD
    A[Farmer App] -->|TensorFlow.js| B(On-Device AI)
    B -->|Quality Grade| C{Marketplace}
    C -->|Bids| D[Buyers/Corporates]
    A -->|Land Records| E[Agri-Trust Engine]
    E -->|Verified Profile| F[Banks/Lenders]
    G[Satellite Data] -.->|API| E
```

---

## 🛠️ Installation & Setup

### Prerequisites
- **Node.js** (v18.0.0 or higher)
- **npm** (v9.0.0 or higher)

### Quick Start
1. **Clone the repository**
   ```bash
   git clone https://github.com/Kakupro/AGRSETU.git
   ```
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Run Development Server**
   ```bash
   npm run dev
   ```
4. **Build for Production**
   ```bash
   npm run build
   ```

---

## 📈 Engineering Highlights (For Recruiters)
- **State Management**: Optimized React hooks for complex marketplace filtering and AI state transitions.
- **Performance**: Zero-dependency UI (Vanilla CSS) for ultra-fast load times in low-bandwidth rural areas.
- **Code Quality**: Strict ESLint configuration and modular component architecture for high maintainability.
- **Responsive Design**: Mobile-first approach ensuring the app is usable on budget smartphones used by the agrarian community.

---

## 🗺️ Roadmap
- [ ] **Blockchain Integration**: For immutable crop traceability from farm to fork.
- [ ] **Hyper-Local Weather APIs**: Integrating IoT soil sensors for predictive irrigation alerts.
- [ ] **Loan Disbursement Engine**: API integrations with major public and private sector banks.

---

## 🤝 Connect
Built with a focus on social impact and technical excellence. 

**Anmol Garg**  
*AI Developer & Software Engineer*  
[Portfolio](https://anmolgarg.me) | [LinkedIn](https://linkedin.com/in/anmol-garg)

---
> "The goal is not just to build an app, but to build a bridge to financial freedom for those who feed the world."
