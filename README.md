# Regular Expression (Regex) Cheat Sheet

A comprehensive, single-page LaTeX cheat sheet for regular expressions, designed for quick reference and printing.

## 📋 Overview

This project provides a beautifully formatted, landscape-oriented A4 cheat sheet covering all essential regex concepts, patterns, and examples. Perfect for developers, students, and anyone working with regular expressions.

## ✨ Features

- **Comprehensive Coverage**: Character classes, anchors, quantifiers, groups, lookarounds, and more
- **Common Patterns**: Ready-to-use regex for emails, URLs, phone numbers, IP addresses, dates, and hex colors
- **Practical Examples**: Real-world use cases with explanations
- **Performance Tips**: Best practices for writing efficient regex patterns
- **Single Page Layout**: Optimized 3-column landscape design for easy printing and reference
- **Professional Formatting**: Clean, color-coded sections using custom LaTeX styling

## 📖 Contents

The cheat sheet includes:

- **Character Classes**: `.`, `\d`, `\w`, `\s`, and character sets
- **Anchors**: `^`, `$`, `\b`, word boundaries
- **Quantifiers**: `*`, `+`, `?`, `{n,m}`, greedy vs. lazy
- **Groups & Lookaround**: Capturing groups, named groups, lookahead/lookbehind
- **Special Characters**: Escape sequences, newlines, tabs, Unicode
- **Flags/Modifiers**: Case insensitive, global, multiline, etc.
- **Common Patterns**: Pre-built regex for typical use cases
- **POSIX Classes**: `[:alnum:]`, `[:alpha:]`, `[:digit:]`, etc.
- **Examples**: Practical demonstrations with explanations
- **Tips & Tricks**: Best practices and helpful resources
- **Performance**: Optimization techniques

## 🚀 Getting Started

### Prerequisites

To compile this LaTeX document, you need:

- **XeLaTeX** (recommended) or another LaTeX distribution
- **LaTeX packages**: `geometry`, `multicol`, `xcolor`, `fontspec`, `tcolorbox`, `array`, `booktabs`

### Compilation

#### Using XeLaTeX (Recommended)

```bash
xelatex regex_cheatsheet.tex
```

#### Using pdfLaTeX

```bash
pdflatex regex_cheatsheet.tex
```

#### Using Overleaf

1. Upload `regex_cheatsheet.tex` to Overleaf
2. Set the compiler to XeLaTeX in the project settings
3. Click "Recompile"

### Output

The compilation will generate a `regex_cheatsheet.pdf` file in landscape A4 format, optimized for printing.

## 🖨️ Printing

For best results:
- Print in **landscape orientation**
- Use **A4 paper** (or adjust geometry settings for letter size)
- Consider printing on cardstock for durability
- Print in color to take advantage of the color-coded sections

## 📂 Project Structure

```
regex - cheatsheet/
├── regex_cheatsheet.tex    # Main LaTeX source file
└── README.md               # This file
```

## 🎨 Customization

You can customize the cheat sheet by modifying:

- **Colors**: Edit `\definecolor` commands for `headercolor` and `sectioncolor`
- **Fonts**: Change `\setmainfont` and `\setmonofont` settings
- **Layout**: Adjust margins in `\usepackage[landscape,margin=1cm]{geometry}`
- **Columns**: Modify `\begin{multicols}{3}` to change column count
- **Content**: Add or remove patterns, examples, and sections as needed

## 🔗 Useful Resources

- [regex101.com](https://regex101.com) - Online regex tester with explanations
- [regexr.com](https://regexr.com) - Interactive regex learning tool
- [MDN Regex Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)

## 📝 License

This project is open source and available for personal and educational use.

## 👤 Author

**Atipat Lorwongam**

## 🤝 Contributing

Suggestions and improvements are welcome! Feel free to:
- Report issues or typos
- Suggest additional patterns or examples
- Propose formatting improvements

## 📌 Version

**Version:** 1.0  
**Last Updated:** January 2026
