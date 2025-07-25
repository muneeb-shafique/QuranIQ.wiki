<body>
  <h1>🔧 Installation Guide - QuranIQ</h1>

  <p>This guide will help you set up the QuranIQ application on your local machine. The application is built using Python and PyQt5, and includes offline support for Quranic text, translation, audio, tajweed, and more.</p>

<h2>📦 Requirements</h2>
  <ul>
    <li>Python 3.8 or above (recommended: 3.10)</li>
    <li>pip (Python package manager)</li>
    <li>Git (optional, for cloning the repo)</li>
  </ul>

<h2>📁 Project Structure</h2>
  <pre>
QuranIQ/
├── Data/
│   ├── quran_dataset.csv
│   ├── audio/
│   │   └── 001/001.mp3, 002.mp3 ...
│   ├── tajweed/
│   │   └── surah_1.json ... surah_114.json
│   └── translation/
│       └── en/ur/fr/... language translation files
├── quran_iq.py
└── README.md
  </pre>

  <h2>🔄 Step-by-Step Installation</h2>

<ol>
    <li><strong>Clone or Download the Project</strong>
      <pre>git clone https://github.com/yourusername/QuranIQ.git</pre>
      <p>Or simply download the ZIP and extract it.</p>
</li>

<li><strong>Navigate to the Project Directory</strong>
      <pre>cd QuranIQ</pre>
 </li>

<li><strong>Create a Virtual Environment (optional but recommended)</strong>
<pre>

# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
</pre>
</li>

<li><strong>Install Dependencies</strong>
 <pre>pip install -r requirements.txt</pre>
<p>If you don’t have <code>requirements.txt</code>, manually install:</p>
<pre>
pip install PyQt5 pandas requests pygame
</pre>
 </li>

<li><strong>Run the Application</strong>
<pre>python quran_iq.py</pre>
</li>
 </ol>

<h2>📌 Note</h2>
<ul>
    <li>Make sure the <code>Data/</code> folder remains in the same directory as your Python script.</li>
    <li>For audio and tajweed to work, keep their structure unchanged.</li>
    <li>App uses local data by default. Only AI summarization (if added) requires internet.</li>
</ul>

<h2>📞 Need Help?</h2>
  <p>For issues, raise an issue on the <a href="https://github.com/muneeb-shafique/QuranIQ/issues">GitHub Issues page</a> or contact the maintainer via GitHub.</p>

  <h2>✅ You're Good to Go!</h2>
  <p>Enjoy using <strong>QuranIQ</strong> — a modern, offline-friendly Quran & Hadith app powered by PyQt5.</p>
</body>
