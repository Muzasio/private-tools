# video-text-extraction

**Turn videos into text you can search.**

![A note made from a video, with summary and key points](images/library.png)

## What is video-text-extraction?

Useful commands and tips are often hidden inside short videos. This tool reads the text on screen and the speech, then writes a note.

**Made with:** Python, Tesseract, Whisper

## Features

- Reads captions in any colour, and text on screen
- Speech to text, on the PC itself
- Note with summary, key points, tools and commands
- Library with search, tags and export

## How to use it

1. Give it a file or a link:

   ```bash
   python3 vte.py video.mp4
   ```
2. Or a whole folder:

   ```bash
   python3 batch.py ~/Videos/reels --recursive
   ```
3. Open the library and search:

   ```bash
   python3 gui.py
   ```

---

[← All tools](../README.md)
