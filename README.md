# Translate As You Type

Translate As You Type is a lightweight and powerful Windows utility designed for real-time, on-the-fly text translation. Seamlessly translate your typing in any application without ever needing to copy, paste, or switch windows. Simply type, press a hotkey, and watch your text instantly transform into your desired language.

Built with C# and WinForms, this tool is optimized for low memory usage and deep integration with the Windows OS, ensuring a smooth and unobtrusive experience.

![image](https://github.com/user-attachments/assets/9fd890fd-dd96-4eaf-b7a4-33ea5983e25f)

## ✨ Features

* **Real-Time Translation:** Translates text as soon as you finish typing.
* **Works Anywhere:** Use it globally in any application—web browsers, text editors, chat clients, and more.
* **Fully Customizable Hotkeys:** Define your own key bindings for starting, ending, clearing, and pausing translation.
* **Low Footprint:** Built with performance in mind for minimal impact on system resources.
* **Application Targeting:** Restrict the tool to only work in specific applications by their window title.
* **Multiple Translator Backends:** Choose from various available translation services.
* **Flexible Output:** The translated text can be output by simulating individual key presses or by pasting directly from the clipboard for speed.

## 🚀 How It Works

The workflow is simple and designed to be invisible.

1.  **Configure:** Set your languages and hotkeys in the main window.
2.  **Activate:** Click the main start button (▶) to make the app listen for your hotkeys in the background.
3.  **Type:** Go to any application and press your designated **Start Key**. Type the sentence you want to translate.
4.  **Translate:** Press your **End Key**. The utility will automatically delete what you just typed and replace it with the translated text.

## 📋 Getting Started

### Requirements
* Windows 10 or newer.
* .NET Desktop Runtime (The installer will typically prompt you if it's missing).

### Installation
1.  Go to the **[Releases](https://github.com/your-username/your-repo/releases)** page of this repository.
2.  Download the latest `.zip` file.
3.  Extract the contents to a folder on your computer.
4.  Run `TranslateAsYouType.exe`.

## ⚙️ Configuration Guide

All settings are configured from the main window:

* **Input Language:** The language you will be typing in. `Auto-Detect` is available but may introduce a slight delay.
* **Translate to:** The target language you want your text to become.
* **Start Button:** The hotkey to press right before you start typing a sentence.
* **End Button:** The hotkey to press after you finish typing. This key triggers the translation.
* **Clear Button:** An optional hotkey to discard the currently captured text without translating.
* **Pause Button:** An optional hotkey to temporarily stop and resume capturing keystrokes.
* **Application:** (Optional) The window title of the program you want this tool to work in. This is case-insensitive and matches if the word is present anywhere in the title (e.g., entering `chrome` will make it work in any Google Chrome window). Leave blank to allow it to work in all applications.
* **Translator:** Select the translation service you wish to use.
* **Delete Start Key:** If checked, the character from your Start Key (if it's a printable character) will also be deleted during the translation replacement.
* **Type via Clipboard:** If checked, the translated text is copied to your clipboard and pasted in one go. This is much faster than the default method of simulating individual keystrokes.

## Demo
https://github.com/user-attachments/assets/58ef1482-81e6-4e0f-a648-fd00d9dd6cee
