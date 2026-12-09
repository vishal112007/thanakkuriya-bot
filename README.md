# தனக்குரிய bot

A chat assistant with a green retro terminal screen. It runs on your own computer or phone. File and photo tools work **offline**. The AI chat needs internet.

## What it can do

| Command | What it does | Internet? |
|---|---|---|
| `/files` | List files in a folder | No |
| `/open 3` | Open item 3 (folder, photo or text) | No |
| `/photos` | Show photo thumbnails | No |
| `/find word` | Search file names and text inside files | No |
| `/summary 3` | Lines, words and top words of a text file | No |
| `/use 3` | Give a text file to the AI | AI part only |
| `/home`, `/back` | Move between folders | No |
| (normal text) | Chat with the AI | Yes |

## Screenshot

<img width="1902" height="917" alt="Screenshot 2026-12-09 035740" src="https://github.com/user-attachments/assets/707de8b2-3a3b-433f-aae2-9c8e8288c192" />

## Demo video


https://github.com/user-attachments/assets/c622f3c6-8782-4a76-bc12-de97013e7b74



## Built with

- Python and Flask (small web server)
- Groq API (free AI service)
- HTML, CSS and JavaScript (the chat screen)

## How to run

1. Install Python 3.
2. Get a free key at https://console.groq.com (API Keys).
3. Install the packages:

   ```
   pip install -r requirements.txt
   ```

4. Create a file named `.env` with one line:

   ```
   GROQ_API_KEY=your_key_here
   ```

5. Start the app:

   ```
   python app.py
   ```

6. Open http://localhost:5000 in your browser.

## Run on Android

Install Termux (or Pydroid 3), install the same packages, and run `python app.py`. Then open http://localhost:5000 in Chrome.

## Safety

- The bot can only **read** files. It cannot delete or change them.
- It can only see one folder. Set it with `PHONEBOT_FOLDER` in `.env`.
- Your key stays in `.env` on your own device. It is never uploaded to GitHub.
- The server listens on `127.0.0.1`, so only your own device can open it.

## What I learned

- Building a Flask server with several API routes
- Keeping secrets out of code with `.env` and `.gitignore`
- Blocking path tricks like `../` with a safe-path check
- Designing an offline-first app, where only the AI part needs internet

## Author

Vishal G, B.Tech Information Technology, Sathyabama
