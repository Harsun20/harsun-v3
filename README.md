# HARSUN — Desktop AI Voice Assistant

HARSUN is a Python-based desktop voice assistant with a futuristic Tkinter interface, speech recognition, text-to-speech output, command automation, web search, Wikipedia summaries, YouTube playback, and local application launching.

Say a command such as **“Harsun, open Chrome”**, **“What time is it?”**, or **“Search Wikipedia for Ada Lovelace”**, and HARSUN processes it and responds by voice.

---

## Features

- Voice activation and command recognition using `speech_recognition`
- Text-to-speech responses using `pyttsx3`, with a Windows PowerShell speech fallback
- Custom desktop GUI built with Tkinter
- Matrix-style animated background
- Real-time microphone-reactive pulse animation
- Chat-style message bubbles for user, assistant, and system messages
- Opens installed Windows applications and known websites
- Performs Google searches
- Searches and summarizes Wikipedia topics
- Plays or searches YouTube content
- Handles time, date, and safe arithmetic commands
- Supports conversational responses for identity, creator, and gratitude questions
- Indexes installed Windows applications through the Start Menu
- Uses fuzzy matching to understand approximate app and website names
- Optional automatic deactivation after a period of inactivity

---

## Commands

HARSUN understands commands such as:

| Command | Example |
|---|---|
| Activate or stop listening | “Harsun, stop listening” |
| Open an application | “Open Notepad” |
| Open a website | “Open YouTube” |
| Search Google | “Google Python tutorials” |
| Search Wikipedia | “Tell me about Albert Einstein” |
| Play YouTube content | “Play relaxing piano music” |
| Search YouTube | “Search YouTube for Python tutorials” |
| Ask the time | “What time is it?” |
| Ask the date | “What is today’s date?” |
| Perform calculations | “Calculate 25 multiplied by 4” |
| Ask about HARSUN | “Who created you?” |
| Shut down | “Goodbye” or “Shut down” |

### Supported applications

The following applications can be opened by voice:

- Notepad
- Calculator
- Command Prompt
- Task Manager
- Paint
- File Explorer
- Windows Settings
- Google Chrome

You can add more applications by editing the `LOCAL_APPS` dictionary in the source code.

### Supported websites

HARSUN includes direct shortcuts for:

- Gmail
- Outlook
- YouTube
- Google Drive
- Google Calendar
- Instagram
- WhatsApp Web
- GitHub
- Google Maps
- LinkedIn
- Netflix

You can add more websites by editing the `WEB_OVERRIDES` dictionary.

---

## How It Works

1. HARSUN listens through the microphone.
2. Speech is converted into text using Google Speech Recognition.
3. The text is normalized by removing wake words and polite phrases.
4. The command router checks built-in handlers in priority order.
5. If a command matches, HARSUN performs the action and speaks the response.
6. If no command matches, HARSUN performs a Google search as a fallback.

The command router supports:

- Shutdown detection
- Conversational responses
- Time and date requests
- Arithmetic calculations
- YouTube commands
- Application launching
- Website opening
- Wikipedia lookups
- Google searches

---

## Project Structure

```text
harsun/
│
├── main.py
├── requirements.txt
├── README.md
│
└── assets/
    └── screenshots/
```

Place the Python source file in the project root as `main.py`, or rename it according to your preferred entry point.

---

## Installation

### Requirements

- Windows 10 or Windows 11
- Python 3.8 or newer
- A working microphone
- Internet connection for speech recognition and web-based features
- PowerShell, included by default on Windows

### Install dependencies

Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt`, install the dependencies directly:

```bash
pip install pyttsx3 requests SpeechRecognition rapidfuzz pywhatkit pyaudio
```

### Run HARSUN

```bash
python main.py
```

The application starts in standby mode and automatically activates after one second.

---

## Required Python Packages

```text
pyttsx3
requests
SpeechRecognition
rapidfuzz
pywhatkit
PyAudio
```

`PyAudio` may require additional installation steps on some Windows systems. If installation fails, use:

```bash
pip install pipwin
pipwin install pyaudio
```

---

## Configuration

### Add a local application

Edit `LOCAL_APPS`:

```python
LOCAL_APPS = {
    "vs code": r"C:\Users\YourUsername\AppData\Local\Programs\Microsoft VS Code\Code.exe",
}
```

Then say:

```text
Harsun, open VS Code
```

### Add a website

Edit `WEB_OVERRIDES`:

```python
WEB_OVERRIDES = {
    "twitter": "[https://twitter.com/](https://twitter.com/)",
}
```

Then say:

```text
Harsun, open Twitter
```

### Enable idle timeout

By default, HARSUN remains active until manually deactivated.

To automatically deactivate after 120 seconds without a command, change:

```python
IDLE_TIMEOUT_SEC = 0
```

to:

```python
IDLE_TIMEOUT_SEC = 120
```

---

## Interface

HARSUN includes:

- A black terminal-inspired interface
- Animated background text
- A voice-reactive circular pulse
- Green terminal-style chat text
- User messages aligned to the left
- HARSUN responses aligned to the right
- System notices centered in the chat area
- An activation button
- A status bar showing the current state

### Status states

| State | Meaning |
|---|---|
| Standby | HARSUN is inactive |
| Active | HARSUN is listening |
| Speaking | HARSUN is processing or responding |

---

## Safety and Privacy

HARSUN uses your microphone to listen for commands while active. Speech recognition may send audio data to an external speech service.

The assistant also accesses:

- Google Search
- Wikipedia
- YouTube
- DuckDuckGo
- Installed Windows applications

Do not use HARSUN for sensitive commands, confidential information, or safety-critical automation without reviewing and securing the code.

---

## Known Limitations

- Speech recognition accuracy depends on microphone quality and background noise.
- Internet access is required for Google Speech Recognition, web search, Wikipedia, and YouTube features.
- Application names may vary across Windows installations.
- The assistant may misinterpret unclear or noisy speech.
- `pywhatkit` is used for YouTube playback and may open a browser window.
- The project is intended as a personal desktop assistant prototype, not a production-ready commercial product.

---

## Future Improvements

Potential enhancements include:

- Offline speech recognition
- Wake-word detection
- Better natural-language command parsing
- Local LLM integration
- Reminder and timer support
- Music player controls
- File search and opening
- System control commands
- Multi-language support
- Improved error handling and logging
- Executable build for easier installation

---

## License

This project is available for personal and educational use.

---

## Author

Developed by **Harsha** as part of the **HARSUN Project**.
