J.A.R.V.I.S. DESKTOP ASSISTANT — PUBLIC SOURCE RELEASE
=====================================================

WHAT THIS IS
------------
A Windows desktop voice-assistant prototype. It is not a browser-based assistant.
It uses Ollama locally for AI responses, Google Speech Recognition for speech-to-text
(which requires an internet connection), and Windows System.Speech for Microsoft David.

FEATURES
--------
- Press Fn+F8 (or F8 if your keyboard exposes it) to speak.
- Five-second voice capture.
- Microsoft David American male voice, if installed/enabled in Windows.
- Ollama with the gemma3:4b model.
- Opens built-in apps and matching Windows Start Menu/Desktop shortcuts.
- Stores a small local name profile in jarvis_memory.json beside the script.
- Uses the Windows default microphone; no machine-specific microphone index.
- Finds FLAC automatically from PATH or common WinGet package locations.

REQUIREMENTS
------------
- Windows 10/11.
- Python 3.12 or 3.13 (64-bit or ARM64, depending on package availability).
  Python 3.15 is not recommended yet because third-party audio wheels may not support it.
- Ollama for Windows: https://ollama.com/download
- FLAC command-line utility: https://xiph.org/flac/
- A microphone and internet connection for Google speech recognition.
- Microsoft David voice installed/enabled for spoken output.

INSTALL
-------
1. Install Python 3.12 or 3.13 and enable the Python launcher (py).
2. Install Ollama from https://ollama.com/download
3. Open Command Prompt and run: ollama pull gemma3:4b
4. Double-click Setup.bat. If winget is available, setup attempts to install FLAC.
5. If setup cannot install FLAC, install the FLAC command-line utility manually and
   ensure flac.exe is on PATH.
6. Double-click Run JARVIS.bat.
7. Press Fn+F8 and speak for up to five seconds. Ctrl+C exits.

FIRST-RUN TROUBLESHOOTING
-------------------------
- If microphone access fails, allow desktop apps to use the microphone in Windows
  Settings > Privacy & security > Microphone, and set the correct default input device.
- If speech is not recognised, speak clearly during the five-second recording and
  check internet access. Google speech recognition is an online service.
- If JARVIS cannot speak, install/enable the English (United States) Microsoft David
  voice in Windows language/speech settings. Some Windows editions do not include it.
- If Ollama is unavailable, start Ollama and run: ollama pull gemma3:4b
- App discovery depends on Windows Start Menu/Desktop shortcuts. Not every installed
  application exposes a shortcut or supports launching this way.

PRIVACY & SECURITY
------------------
- Audio is sent to Google's speech recognition service for transcription.
- Text prompts are sent to the local Ollama service at 127.0.0.1:11434.
- This prototype launches apps by matching shortcut names; it is not designed to run
  arbitrary shell commands.
- Review the source before running it. Only download releases from a source you trust.
- The memory file stores the configured display name locally in plain text.

PUBLISHING / DISTRIBUTION
-------------------------
This is a source-code release, not a signed Windows installer or standalone EXE.
The recipient must install Python, Ollama, FLAC, and the dependencies. A packaged EXE
would need to be built and tested on target Windows architectures (x64 and ARM64)
before being advertised as supported. Do not promise universal compatibility yet.

PROJECT CREDITS
---------------
Designed by Vedant Goyal
