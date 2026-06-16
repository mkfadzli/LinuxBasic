# Linux Basics

A single-page Linux fundamentals reference for beginners who want a practical path through the command line, filesystems, networking, permissions, services, scripting, and common security tooling concepts.

The project is built as a static HTML page, so it can be opened directly in a browser or hosted with GitHub Pages.

## Contents

- Linux setup and terminal basics
- Filesystem navigation and file management
- Text viewing, filtering, and replacement
- Network inspection and configuration
- Package management with `apt`
- File permissions, processes, and shell variables
- Bash scripting and Python fundamentals
- Compression, storage, logging, services, Tor, Wi-Fi, Bluetooth, and kernel modules

## Getting Started

Open [index.html](index.html) in any modern browser.

No package installation or build step is required.

## GitHub Pages

This repository includes a GitHub Actions workflow that publishes the static site from the repository root.

To enable it:

1. Push this repository to GitHub.
2. Open the repository settings.
3. Go to **Pages**.
4. Set **Source** to **GitHub Actions**.

## Project Structure

```text
.
|-- index.html
|-- README.md
|-- LICENSE
|-- CONTRIBUTING.md
|-- SECURITY.md
|-- .editorconfig
|-- .gitattributes
|-- .gitignore
|-- .nojekyll
`-- .github/
    `-- workflows/
        `-- pages.yml
```

## Notes

Some examples reference cybersecurity tools and workflows. Use them only in environments where you have explicit authorization.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
