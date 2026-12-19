"""
JARVIS - a simple personal voice assistant in Python.

Setup (run these once in your terminal / command prompt):
    pip install pyttsx3 SpeechRecognition pyaudio

If pyaudio fails to install, no problem: Jarvis will let you TYPE
your commands instead of speaking them.

Run it with:
    python jarvis.py
"""

import datetime
import random
import webbrowser

import pyttsx3

# Speech recognition is optional. If it is missing, we fall back to typing.
try:
    import speech_recognition as sr
except ImportError:
    sr = None


# ---------- Voice output ----------
engine = pyttsx3.init()
engine.setProperty("rate", 175)  # speaking speed


def speak(text):
    """Print what Jarvis says and also say it out loud."""
    print("Jarvis:", text)
    engine.say(text)
    engine.runAndWait()


# ---------- Voice input ----------
def listen():
    """Listen to the microphone and return what you said as lowercase text.
    If the microphone is not available, ask you to type instead."""
    if sr is not None:
        try:
            recognizer = sr.Recognizer()
            with sr.Microphone() as source:
                print("Listening...")
                recognizer.adjust_for_ambient_noise(source, duration=0.5)
                audio = recognizer.listen(source)
            try:
                return recognizer.recognize_google(audio).lower()
            except sr.UnknownValueError:
                return ""  # could not understand
            except sr.RequestError:
                speak("I can't reach the speech service. Check your internet.")
                return ""
        except (OSError, AttributeError):
            pass  # no microphone or pyaudio missing -> use typing below

    return input("You: ").lower().strip()


# ---------- Things Jarvis can do ----------
JOKES = [
    "Why do programmers prefer dark mode? Because light attracts bugs.",
    "I would tell you a UDP joke, but you might not get it.",
    "There are 10 kinds of people: those who understand binary and those who don't.",
]


def greet():
    hour = datetime.datetime.now().hour
    if hour < 12:
        part = "Good morning"
    elif hour < 18:
        part = "Good afternoon"
    else:
        part = "Good evening"
    speak(f"{part}. I am Jarvis, at your service. How can I help?")


def handle(command):
    """Look at the command and decide what to do. Returns False to quit."""
    if command == "":
        return True

    if "time" in command:
        now = datetime.datetime.now().strftime("%I:%M %p")
        speak(f"The time is {now}")

    elif "date" in command or "today" in command:
        today = datetime.datetime.now().strftime("%A, %d %B %Y")
        speak(f"Today is {today}")

    elif "open youtube" in command:
        speak("Opening YouTube")
        webbrowser.open("https://www.youtube.com")

    elif "open google" in command:
        speak("Opening Google")
        webbrowser.open("https://www.google.com")

    elif command.startswith("search for"):
        query = command.replace("search for", "", 1).strip()
        speak(f"Searching for {query}")
        webbrowser.open(f"https://www.google.com/search?q={query}")

    elif "joke" in command:
        speak(random.choice(JOKES))

    elif "your name" in command or "who are you" in command:
        speak("I am Jarvis, your personal assistant.")

    elif "exit" in command or "quit" in command or "goodbye" in command:
        speak("Goodbye. Shutting down.")
        return False

    else:
        speak("Sorry, I don't know that command yet.")

    return True


# ---------- Main program ----------
def main():
    greet()
    running = True
    while running:
        command = listen()
        print("You said:", command)
        running = handle(command)


if __name__ == "__main__":
    main()
