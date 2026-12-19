<h1 align="center">
  📘 Multilingual README Template
</h1>

<p align="center">
  Customizable, well-structured software project README templates in <strong>20 languages</strong>.
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#available-languages">Available Languages</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#how-to-use">How to Use</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a> •
  <a href="#author">Author</a>
</p>

---

## Introduction

**Multilingual README Template** is a repository of reusable, ready-to-customize `README.md` templates designed for software projects of different types and sizes.

Writing clear, well-organized documentation takes time—especially when maintaining projects for international audiences. This repository provides a consistent, complete template translated into **20 languages**, with working navigation between every version so developers can pick a language, replace the placeholders, and publish professional documentation quickly.

---

## Features

- **20 Available Languages:** Complete, natural technical translations covering Latin, Cyrillic, CJK, Arabic (RTL), Devanagari, Greek, and Thai scripts.
- **Reusable and Customizable Templates:** Clear `{Placeholder}` markers make it straightforward to adapt every section—from project overview and demos to installation and licensing.
- **Structured Project Documentation:** Includes 14 standardized sections covering Deliverable Description, About the Project, Features, Layout, Widgets, Demo, Prerequisites, Installation and Execution, How to Use, Technologies Used, Future Improvements, How to Contribute, Contributors, and License.
- **Multilingual Navigation:** Every template starts with a unified language selector linking to all 20 versions, includes a local section menu, and provides working back-to-menu and back-to-top anchors.
- **HTML and Markdown Support:** Combines standard GitHub Flavored Markdown (headings, checklists, tables, fenced code blocks) with clean HTML layout helpers (centered headers, image sizing, anchor IDs, and RTL direction handling for Arabic).

---

## Available Languages

Select any language below to open its complete template inside [`docs/`](docs/):

| # | Language | Native Name | Code | File |
| --- | --- | --- | --- | --- |
| 1 | Portuguese (Brazil) | 🇧🇷 Português (Brasil) | `pt-BR` | [`docs/README.pt-BR.md`](docs/README.pt-BR.md) |
| 2 | English | 🇺🇸 English | `en` | [`docs/README.en.md`](docs/README.en.md) |
| 3 | Spanish | 🇪🇸 Español | `es` | [`docs/README.es.md`](docs/README.es.md) |
| 4 | French | 🇫🇷 Français | `fr` | [`docs/README.fr.md`](docs/README.fr.md) |
| 5 | German | 🇩🇪 Deutsch | `de` | [`docs/README.de.md`](docs/README.de.md) |
| 6 | Chinese (Simplified) | 🇨🇳 简体中文 | `zh-CN` | [`docs/README.zh-CN.md`](docs/README.zh-CN.md) |
| 7 | Japanese | 🇯🇵 日本語 | `ja` | [`docs/README.ja.md`](docs/README.ja.md) |
| 8 | Russian | 🇷🇺 Русский | `ru` | [`docs/README.ru.md`](docs/README.ru.md) |
| 9 | Italian | 🇮🇹 Italiano | `it` | [`docs/README.it.md`](docs/README.it.md) |
| 10 | Korean | 🇰🇷 한국어 | `ko` | [`docs/README.ko.md`](docs/README.ko.md) |
| 11 | Dutch | 🇳🇱 Nederlands | `nl` | [`docs/README.nl.md`](docs/README.nl.md) |
| 12 | Polish | 🇵🇱 Polski | `pl` | [`docs/README.pl.md`](docs/README.pl.md) |
| 13 | Turkish | 🇹🇷 Türkçe | `tr` | [`docs/README.tr.md`](docs/README.tr.md) |
| 14 | Arabic (RTL) | 🇸🇦 العربية | `ar` | [`docs/README.ar.md`](docs/README.ar.md) |
| 15 | Hindi | 🇮🇳 हिन्दी | `hi` | [`docs/README.hi.md`](docs/README.hi.md) |
| 16 | Indonesian | 🇮🇩 Bahasa Indonesia | `id` | [`docs/README.id.md`](docs/README.id.md) |
| 17 | Ukrainian | 🇺🇦 Українська | `uk` | [`docs/README.uk.md`](docs/README.uk.md) |
| 18 | Greek | 🇬🇷 Ελληνικά | `el` | [`docs/README.el.md`](docs/README.el.md) |
| 19 | Thai | 🇹🇭 ไทย | `th` | [`docs/README.th.md`](docs/README.th.md) |
| 20 | Vietnamese | 🇻🇳 Tiếng Việt | `vi` | [`docs/README.vi.md`](docs/README.vi.md) |

---

## Project Structure

```text
readme-template/
├── docs/
│   ├── README.pt-BR.md
│   ├── README.en.md
│   ├── README.es.md
│   ├── README.fr.md
│   ├── README.de.md
│   ├── README.zh-CN.md
│   ├── README.ja.md
│   ├── README.ru.md
│   ├── README.it.md
│   ├── README.ko.md
│   ├── README.nl.md
│   ├── README.pl.md
│   ├── README.tr.md
│   ├── README.ar.md
│   ├── README.hi.md
│   ├── README.id.md
│   ├── README.uk.md
│   ├── README.el.md
│   ├── README.th.md
│   ├── README.vi.md
│   └── LICENSE
└── README.md
```

---

## How to Use

### 1. Choose a language

Browse the [Available Languages](#available-languages) table above and open the template file matching the language you want (for example, [`docs/README.en.md`](docs/README.en.md) or [`docs/README.pt-BR.md`](docs/README.pt-BR.md)).

### 2. Copy the template

You can either copy the raw file contents directly from GitHub or clone this repository locally:

```bash
git clone https://github.com/zAllan404/readme-template.git
```

Copy your chosen file from `docs/` into the root of your own repository and rename it to `README.md`.

### 3. Customize the placeholders

Replace the `{...}` placeholders throughout the file with your project's details, such as:

- Project title and status (`Completed` or the alternative `Under Construction` block in the HTML comment).
- Project descriptions, features checklists, prerequisites, technologies, and roadmap items.
- URLs (`{PROJECT_URL}`, `{VIDEO_URL}`, `{REPOSITORY_URL}`) and commands (`{INSTALLATION_COMMAND}`, `{EXECUTION_COMMAND}`).
- Contributor table rows and author name in the footer.

### 4. Update relative paths and media assets

When placing a template in your own repository's root directory:

- Remove the `../README.md` repository home link in the footer if you do not need it (the `[LICENSE](LICENSE)` link already points to your project root's `LICENSE` file).
- If you are only using a single language, you may remove the language selector at the top and the "Select another language" link beneath the title.
- Add your own screenshots and GIFs at the referenced placeholder paths (or update the `src`/Markdown paths to match your project):
  - `assets/images/layout/tela-inicial.png`
  - `assets/images/layout/desktop.png`
  - `assets/images/layout/mobile.png`
  - `assets/images/widgets/widget-1.png`
  - `assets/images/widgets/widget-2.png`
  - `assets/images/demo/demonstracao.gif`
  - `assets/images/demo/imagem-1.png`
  - `assets/images/demo/imagem-2.png`

### 5. Publish to GitHub

Commit and push your customized `README.md` to your repository:

```bash
git add README.md
git commit -m "docs: add project README"
git push
```

---

## Contributing

Contributions are welcome—especially translation reviews, phrasing improvements, bug fixes, and structural refinements.

1. Fork this repository.
2. Clone your fork to your local machine.
3. Create a branch for your change:

```bash
git checkout -b docs/my-improvement
```

4. Make your edits, ensuring that:
   - Existing sections, HTML comments, anchors, image paths, and code blocks remain intact.
   - All 20 language selector links stay consistent across `docs/` and the root `README.md`.
   - Translations remain natural, accurate, and consistent in terminology.
5. Commit your changes:

```bash
git commit -m "docs: improve translation clarity"
```

6. Push your branch and open a Pull Request describing your changes:

```bash
git push origin docs/my-improvement
```

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](docs/LICENSE) file for the full license text.

---

## Author

- **Allan** — [@zAllan404](https://github.com/zAllan404)
