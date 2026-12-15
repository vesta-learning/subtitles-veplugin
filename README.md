<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# <img src="icon.png" alt="" height="42" align="absmiddle"> Subtitles

[![CI](https://github.com/vesta-learning/subtitles-veplugin/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/vesta-learning/subtitles-veplugin/actions/workflows/release.yml) [![Release](https://img.shields.io/github/v/release/vesta-learning/subtitles-veplugin)](https://github.com/vesta-learning/subtitles-veplugin/releases/latest) [![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab)](https://www.python.org/downloads/) [![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue)](LICENSE)

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=github&style=flat)](https://github.com/sponsors/pierspad) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Donate-yellow?logo=buymeacoffee)](https://buymeacoffee.com/pierspad) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi)](https://ko-fi.com/pierspad)

Find subtitles on OpenSubtitles or extract a track from a local video. Send the result straight to Flashcards or Synchronize in [Vesta](https://github.com/vesta-learning/vesta).

## Install

Use [Vesta](https://github.com/vesta-learning/vesta/releases/latest) and Python 3.9+. In **Plugins → Repository URL**, paste

```text
https://github.com/vesta-learning/subtitles-veplugin
```

Choose **Install Plugin**, review the request for network access, downloads and the Vesta CLI and enable the plugin.

## First run

Open **Subtitles** and choose a source.

- **Local video** — Open **Settings → Local Video File**, select a video and extract a subtitle track with FFmpeg. No API key is required.
- **OpenSubtitles** — [Request a Consumer API key](https://www.opensubtitles.com/en/consumers), enter it in **Settings**, then search for a title and download a result.

In **Downloads**, choose **Use in Flashcards** or **Use in Synchronize**. See the [user guide](GUIDE.md) for download history, file removal and retiming.

## Contributing

[Report a bug](https://github.com/vesta-learning/subtitles-veplugin/issues/new) or send a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup and tests.

## LLM Disclosure

OpenAI Codex assisted with development, tests, documentation and the plugin icon. Online subtitle results come from OpenSubtitles.

## License

Licensed under the [GNU General Public License v3 or later](LICENSE).
