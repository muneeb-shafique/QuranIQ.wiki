<body>
  <h1>📖 QuranIQ - AI-Powered Quran & Hadith Explorer</h1>
  <p><strong>QuranIQ</strong> is a modern offline desktop application developed using <em>Python</em> and <em>PyQt5</em> that enables users to interact with the Quran and Hadith through a clean, responsive, and feature-rich interface. It supports multilingual translations, audio playback, tajweed visualization, and future-ready AI integrations.</p>

  <hr>

  <h2>📂 Project Contents</h2>
  <ul>
    <li>✔️ Quranic Text and Translations (25+ languages)</li>
    <li>🔊 Audio Playback of Individual Ayahs & Full Surahs</li>
    <li>🎨 Tajweed Highlighting per Verse</li>
    <li>🔍 Full-text Search (Arabic & English)</li>
    <li>📚 Hadith Section (AI-based – Coming Soon)</li>
    <li>🧠 Modular AI Plugin Design</li>
  </ul>

  <hr>

  <h2>🛠 Technologies Used</h2>
  <table border="1" cellpadding="10" cellspacing="0">
    <thead>
      <tr>
        <th>Technology</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Python 3.11</td>
        <td>Core application logic and data handling</td>
      </tr>
      <tr>
        <td>PyQt5</td>
        <td>Modern GUI with stacked widgets and custom animations</td>
      </tr>
      <tr>
        <td>Pandas</td>
        <td>Quran data parsing from CSV</td>
      </tr>
      <tr>
        <td>JSON</td>
        <td>Surah metadata, translations, and tajweed rules</td>
      </tr>
      <tr>
        <td>MP3 Audio</td>
        <td>Offline ayah and surah recitations</td>
      </tr>
      <tr>
        <td>Requests</td>
        <td>Fetching external translations when needed</td>
      </tr>
    </tbody>
  </table>

  <hr>

  <h2>📁 Dataset Structure</h2>
  <pre>
/Data/
├── quran_dataset.csv
├── audio/
│   └── 001/
│       ├── index.json
│       ├── 001.mp3
│       ├── 002.mp3
├── translation/
│   └── en/
│       └── en_translation_1.json
├── tajweed/
│   └── surah_1.json
  </pre>

  <hr>

  <h2>🔊 Audio Support</h2>
  <ul>
    <li>Each Surah has a folder with all Ayah MP3 files</li>
    <li>Includes <code>index.json</code> with metadata (file name, size, etc.)</li>
    <li>Supports:
      <ul>
        <li>✅ Single Ayah Playback</li>
        <li>✅ Full Surah Playback (Auto-scroll & highlight)</li>
        <li>✅ Stop/Start toggling</li>
      </ul>
    </li>
  </ul>

  <hr>

  <h2>🎨 Tajweed Rules</h2>
  <p>Each Surah has a corresponding <code>surah_X.json</code> file inside the <code>tajweed/</code> folder containing Tajweed rules and color-coded index markers.</p>
  <p>Rules are rendered using Unicode-safe text spans and mapped to color highlights based on rule types.</p>
  
  <table border="1" cellpadding="8" cellspacing="0">
    <thead>
      <tr>
        <th>Tajweed Rule</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>hamzat_wasl</td>
        <td>Connective Hamza (silent when preceded)</td>
      </tr>
      <tr>
        <td>lam_shamsiyyah</td>
        <td>Lām assimilated into solar letters</td>
      </tr>
      <tr>
        <td>madd_2 / madd_6 / madd_246</td>
        <td>Prolongation marks with different counts</td>
      </tr>
    </tbody>
  </table>

  <hr>

  <h2>🔍 Search Functionality</h2>
  <p>Full-text search is available across all ayahs using English or Arabic keywords.</p>
  <ul>
    <li>Results include Surah, Ayah number, and translation</li>
    <li>Case-insensitive and supports Unicode for Arabic search</li>
  </ul>

  <hr>

  <h2>🌍 Translation Support</h2>
  <ul>
    <li>25+ supported languages via <code>translation/</code> folder</li>
    <li>Fallback to Quran.com API when local data is missing</li>
    <li>Supports:
      <ul>
        <li>Manual trigger by clicking "Translate"</li>
        <li>Inline rendering under default English translation</li>
      </ul>
    </li>
  </ul>

  <hr>

  <h2>🧠 Future Features</h2>
  <ul>
    <li>AI-powered Hadith summarization</li>
    <li>Daily verse recommendations</li>
    <li>Personal notes and tagging</li>
    <li>Dark/Light theme switcher</li>
  </ul>

  <hr>

  <h2>📜 License</h2>
  <p>This project is licensed under the <strong>MIT License</strong>. Feel free to use, modify, and distribute it for personal or commercial use with proper credit to the original author.</p>

  <hr>

  <p style="text-align:center;">Made with 🤍 by Muneeb Shafique</p>
</body>
