<body>
  <h1>📂 Data Structure - QuranIQ</h1>

  <p>
    QuranIQ uses a well-organized folder and file structure to manage Quranic text, translations, audio, and tajweed annotations. This structure ensures modularity, easy access, and compatibility with modern UI-based Quran applications.
  </p>

  <h2>🗂 Folder Overview</h2>
  <table border="1" cellpadding="8" cellspacing="0">
    <thead>
      <tr>
        <th>Folder</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>Data/</code></td>
        <td>Main folder containing all Quran-related data files.</td>
      </tr>
      <tr>
        <td><code>Data/quran_dataset.csv</code></td>
        <td>Flat CSV file containing ayah-level metadata and text in Arabic and English.</td>
      </tr>
      <tr>
        <td><code>Data/audio/</code></td>
        <td>Contains audio files for each surah and its ayahs. Organized by surah number (e.g., 001, 002...114).</td>
      </tr>
      <tr>
        <td><code>Data/tajweed/</code></td>
        <td>JSON files describing tajweed rules applied to each ayah of a surah.</td>
      </tr>
      <tr>
        <td><code>Data/translation/</code></td>
        <td>Language-specific translation files (JSON), organized by language codes (e.g., <code>en</code>, <code>ur</code>, etc.).</td>
      </tr>
    </tbody>
  </table>

  <h2>📑 quran_dataset.csv</h2>
  <p>This CSV serves as the primary source of structured Quranic data.</p>
  <pre>
surah_no,surah_name_en,surah_name_ar,surah_name_roman,
ayah_no_surah,ayah_no_quran,ayah_ar,ayah_en,
ruko_no,juz_no,manzil_no,hizb_quarter,
total_ayah_surah,total_ayah_quran,place_of_revelation,
sajah_ayah,sajdah_no,no_of_word_ayah,list_of_words
  </pre>

  <h3>Example Entry</h3>
  <pre>
1,The Opener,الفاتحة,Al-Fatihah,
1,1,بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ,
"In the Name of Allah—the Most Compassionate, Most Merciful.",
1,1,1,1,7,6236,Meccan,FALSE,NA,4,
[بِسْمِ,ٱللَّهِ,ٱلرَّحْمَٰنِ,ٱلرَّحِيمِ]
  </pre>

  <h2>🎧 Audio File Structure</h2>
  <p>Audio files are organized per Surah and Ayah.</p>
  <pre>
Data/audio/
├── 001/
│   ├── 001.mp3
│   ├── 002.mp3
│   └── index.json
├── 002/
│   ├── 001.mp3
│   └── ...
...
  </pre>

  <h3>index.json Example</h3>
  <pre>
{
  "index": "001",
  "verse": {
    "verse_1": { "file": "001.mp3", "size": 27426, "unit": "26,78 KB" },
    "verse_2": { "file": "002.mp3", "size": 26773, "unit": "26,15 KB" }
  },
  "count": 7
}
  </pre>

  <h2>🧠 Tajweed Annotation Structure</h2>
  <p>Each file corresponds to one Surah. Tajweed annotations define the rule and the character position.</p>
  <pre>
Data/tajweed/surah_1.json
</pre>

  <h3>Sample Tajweed Entry</h3>
  <pre>
{
  "index": "001",
  "verse": {
    "verse_1": [
      { "start": 7, "end": 8, "rule": "hamzat_wasl" },
      { "start": 24, "end": 25, "rule": "madd_2" }
    ]
  }
}
  </pre>

  <h2>🌍 Translations</h2>
  <p>Stored per language and per surah.</p>
  <pre>
Data/translation/
├── en/
│   ├── en_translation_1.json
│   ├── en_translation_2.json
│   └── ...
├── ur/
│   └── ur_translation_1.json
...
  </pre>

  <h3>Sample Translation JSON</h3>
  <pre>
{
  "index": "001",
  "verse": {
    "verse_1": "In the name of Allah, the Most Gracious, the Most Merciful."
  }
}
  </pre>

  <h2>🧾 Summary</h2>
  <ul>
    <li>✅ <strong>quran_dataset.csv</strong>: Unified ayah data</li>
    <li>✅ <strong>audio</strong>: Surah-wise audio mp3s</li>
    <li>✅ <strong>tajweed</strong>: Annotation with tajweed rules</li>
    <li>✅ <strong>translation</strong>: Language-based JSON translations</li>
  </ul>

  <h2>📬 Questions?</h2>
  <p>For structure-related questions or new data suggestions, visit the <a href="https://github.com/muneeb-shafique/QuranIQ/discussions">Discussions</a> section.</p>
</body>
