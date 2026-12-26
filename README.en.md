# txt2epub

[中文](README.md) | English

A **single-file, offline HTML** converter that turns plain `.txt` files into well-typeset **EPUB 3** e-books right inside your browser—zero installation, zero uploads.

## Features

1. **Automatic encoding detection (UTF-8 / GB18030 / GBK)**: Legacy Chinese and Unicode text files load cleanly without garbled characters.
2. **5 smart chapter-splitting rules**: Detects numbered chapters (`Chapter X`, `第X章/回/卷/节/番外`), bracketed headers, and short standalone lines, with live editing and toggling.
3. **Built-in cover studio**: 6 minimalist paper/gradient presets plus custom cover image upload.
4. **Spec-compliant EPUB 3 output**: Uncompressed first `mimetype` entry, `nav.xhtml`, backward-compatible `toc.ncx`, clean reading CSS, and embedded cover—ready for Apple Books, Kindle, WeRead, Moon+ Reader, and more.

## Usage

Open `index.html` in any modern browser, drop in a `.txt` file, review chapters and cover, and export your `.epub`.

## Privacy

All parsing and ZIP/EPUB packaging run locally in your browser. Your files never leave your device.

## License

MIT
