🎓 VTU Performance Analyzer
Your AI-Powered Academic Success Partner

Hero Banner


Stop calculating grades manually. Start achieving more.

Upload your VTU result PDF → Get instant SGPA/CGPA → Receive AI-powered study recommendations


React Flask Gemini Scikit-Learn


🚀 Get Started · ✨ Features · 🛠️ Tech Stack


😫 The Problem
Every VTU student knows the struggle:

📝 Manual calculations — Spending hours computing SGPA/CGPA from result PDFs
🤷 No guidance — Knowing you failed, but not knowing how to improve
📉 No visibility — Unable to track academic trends across semesters
🔮 Uncertainty — No idea what to expect next semester

💡 The Solution
VTU Performance Analyzer transforms your academic journey with intelligent automation:

Upload	Analyze	Predict	Succeed
📄	📊	🔮	🎯
Drop your PDF	Instant SGPA/CGPA	ML-powered forecasts	AI study plans

✨ Why Choose VTU Performance Analyzer?
📄 Zero Manual Entry
Drag. Drop. Done.

Our intelligent PDF parser extracts marks, subject codes, and credits automatically. No more typing. No more errors.

🤖 AI Study Advisor
Personalized guidance powered by Google Gemini

"How do I clear Engineering Maths?" — Get specific, actionable study strategies based on YOUR performance data.

📈 Visual Analytics
See your academic story unfold

Beautiful, interactive charts reveal your performance trends. Identify patterns. Celebrate growth. Spot areas for improvement.

🔮 Predictive Intelligence
Know your future before it happens

Machine learning analyzes your historical data to forecast next semester's SGPA. Plan ahead. Stay prepared.

⚡ Lightning Fast
Results in seconds, not hours

What used to take an entire evening now takes less than 5 seconds. Upload → Analyze → Insights. That simple.

🔒 Privacy First
Your data stays yours

PDFs are processed in-memory and immediately discarded. No storage. No tracking. Complete peace of mind.


🎬 How It Works


Step	What Happens	Technology
1️⃣	Upload your VTU result PDF via drag & drop	React Dropzone
2️⃣	Parse — Extract subject codes, marks, credits automatically	PyMuPDF + Regex
3️⃣	Calculate — Compute SGPA/CGPA using VTU 2022 scheme formula	Python + Pandas
4️⃣	Visualize — Generate interactive performance trend charts	Chart.js
5️⃣	Predict — Forecast next semester's SGPA using ML	Scikit-Learn
6️⃣	Advise — Get personalized study tips for weak subjects	Google Gemini AI

🔧 Under the Hood
📄 PDF Engine
PyMuPDF + Regex

Extracts subject codes (e.g., BCS401), marks, and results with surgical precision from official VTU result PDFs.

🧮 Grade Calculator
VTU 2022 Scheme

Applies the official weighted formula:

SGPA = Σ(Credits × Grade Points) / Σ(Total Credits)

🔮 Prediction Model
Scikit-Learn Linear Regression

Analyzes your historical SGPA data across semesters to forecast future academic performance.

🤖 AI Study Advisor
Google Gemini 2.5 Flash

Identifies weak subjects and generates specific, actionable recovery strategies tailored to your performance.


🛠️ Built With Modern Technology
Frontend
Technology	Purpose
React	Dynamic, responsive UI
Chart.js	Beautiful data visualizations
TailwindCSS	Modern, clean styling
Backend
Technology	Purpose
Flask	Fast, lightweight API server
Python	Core processing engine
Gemini	Generative AI capabilities

🚀 Quick Start
Prerequisites
✅ Python 3.10+
✅ Node.js 18+
✅ Google Gemini API Key
Installation
1️⃣ Clone the repository

git clone https://github.com/electrifiedchan/vtu-performance-analyzer.git
cd vtu-performance-analyzer
2️⃣ Set up the Backend

cd backend
python -m venv venv

# Windows
.\venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt
3️⃣ Configure Environment

Create a .env file in the backend/ directory:

GEMINI_API_KEY=your_api_key_here
4️⃣ Set up the Frontend

cd ../frontend
npm install
5️⃣ Launch the Application

Terminal 1 — Backend:

cd backend
python app.py
Terminal 2 — Frontend:

cd frontend
npm start
6️⃣ Open your browser

Navigate to http://localhost:3000 and upload your first result PDF! 🎉


📁 Project Architecture
vtu-performance-analyzer/
│
├── 🔧 backend/
│   ├── app.py              # Flask server, ML model, Gemini integration
│   ├── parser.py           # PDF parsing engine with regex patterns
│   ├── requirements.txt    # Python dependencies
│   └── .env                # API keys (git-ignored)
│
├── 🎨 frontend/
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Application views
│   │   └── App.js          # Root component
│   └── package.json        # Node dependencies
│
└── 📖 README.md

🤝 Contributing
We welcome contributions! Whether it's:

🐛 Bug fixes
✨ New features
📖 Documentation improvements
💡 Ideas and suggestions
Feel free to open an issue or submit a pull request.
