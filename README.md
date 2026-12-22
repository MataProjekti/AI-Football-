# ⚽ AI Football Match Analysis Platform
 
**Track football matches, view results and get AI-generated match predictions.**
 
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
 
<p align="center">
  <img src="assets/preview.png.png" alt="AI Football Match Analysis preview" width="100%">
</p>
 
## ✨ Features
 
- **Live data:** fixtures, results, leagues and club logos from API-Football.
- **Search and filters:** by date, country, league, team and match status.
- **AI predictions:** win, draw and loss probabilities, predicted score and estimated lineups.
- **Protected API keys:** requests to external services go through the backend.
 
## 🏗️ Architecture
 
```mermaid
flowchart LR
    A[React + Vite] --> B[Node.js / Express]
    B --> C[API-Football]
    B --> D[Google Gemini API]
```
 
## 🚀 Run locally
 
**Prerequisites:** Node.js (LTS), an API-Football key and a Google Gemini API key.
 
1. Clone the repository and run `npm install` (in each folder that has a `package.json`).
2. Create a `.env` file for the backend with your keys (never commit it):
 
   ```env
   API_FOOTBALL_KEY=your_key
   GEMINI_API_KEY=your_key
   ```
 
3. Start the backend and the frontend using the scripts in `package.json`.
 
## ⚠️ Disclaimer
 
Predictions and lineups are AI estimates, not facts or betting advice.
 
## 👤 Author
 
**Mateja Aleksov** · [GitHub](https://github.com/MataProjekti) · [LinkedIn](https://www.linkedin.com/in/mateja-aleksov-03aa35272)
 
