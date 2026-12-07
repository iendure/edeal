# edeal_epub2md v1.2

Interactive Arch Linux TUI batch converter (`edeal_epub2md_tui_1.2.py`) from EPUB to standardized multilingual Markdown books with XML/OPF/Calibre metadata priority, part/chapter resolution, `index.yaml` metadata, cross-platform filename sanitization, and book-wide image numbering.

## System Installation on Arch Linux (No `--break-system-packages` Needed)

`markdownify` is packaged officially in Arch Linux as `python-markdownify` (`extra` repository):

~~~bash
sudo pacman -Syu --needed python python-ebooklib python-beautifulsoup4 python-rich python-prompt_toolkit python-yaml python-markdownify
~~~

## Standardized Folder & File Structure

~~~text
[[lang]] ((Name Lastname)) [[year; fiction|non-fiction]] {{genre_1, genre_2, genre_3}} Title/
├── index.yaml
└── part_##/
    └── chapter_##/
        ├── index.md
        └── image-###.{jpg|png|gif|svg}
~~~

- Prologue, preface, foreword, introduction, epilogue, afterword, appendix, and localized equivalents are converted as chapters inside `part_01`.
- Image numbering (`image-###`) increments sequentially across the entire book.
- Existing targets prompt for: `Skip`, `Overwrite chapter`, `Overwrite entire book`, and `Overwrite all books`.

## Author & Links

- **Author:** ENDURE (`@iendure`)
- **Website:** [endure.digital](https://endure.digital)
- **GitHub:** [github.com/iendure](https://github.com/iendure)
- **YouTube:** [@endure.digital](https://www.youtube.com/@endure.digital)
