# Pewarna Suku Kata — Malay Syllable Colorizer

Live: https://suku-kata-rho.vercel.app

A free reading aid for children learning to read Bahasa Melayu. Paste any
Malay text and every word is split into its syllables (*suku kata*), each
syllable in its own colour — the way Malaysian pre-school and Year 1 teachers
teach reading (*se-la-mat*, *ma-kan*).

## What it does
- **Auto-detects Malay syllables** (open/closed syllables, `ng`, `ny`, `sy`,
  `kh`, `gh` digraphs, diphthongs `ai`, `au`, `oi`).
- **Voice reader** — reads the phonics pattern aloud with the browser's Malay
  voice: letters → syllable → word (*s, e, se · l, a, la · m, a, t, mat · selamat*).
- **Printable PDF** worksheets for class or home.
- **Copy as HTML** to paste coloured text into documents.
- Bahasa Melayu / English interface.

## Run it
No build, no install. Open `index.html` in a browser, or serve the folder
with any static host.

## Privacy and security
Everything runs in your browser. No tracking, no accounts, no data sent
anywhere. See [SECURITY.md](SECURITY.md).

## Contributing
Issues and pull requests are welcome — especially syllable rules for words
the splitter gets wrong. Please include the word and the correct split.

## Licence
MIT — see [LICENSE](LICENSE). Made by JRV Systems, Malaysia.
