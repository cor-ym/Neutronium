<p align="center"><img src="logo.svg" width="120" alt="The Neutronium logo: an orbit around an amber star"></p>

<h1 align="center">Neutronium</h1>

<p align="center"><b>AI models that run on your own PC.</b><br>
Made by Makaria: <a href="https://www.makariatech.com">www.makariatech.com</a></p>

Neutronium is a Windows app for big AI models on ordinary computers. A model that normally needs a server fits on your drive, runs on your processor or graphics card, and answers you without sending your chats anywhere.

## What you can do with it

- **Chat.** Ask, learn, write, plan. Answers appear word by word, and you can stop, edit and try again at any time.
- **Work with your files.** Drop in Word, PDF, Excel, PowerPoint, text or code and ask about it.
- **Make things.** Documents, slides, spreadsheets, diagrams and web pages open next to the chat, and you can change them by hand.
- **Write software.** The Code tab makes and changes projects in many languages, runs them, and shows you every line it changed.
- **Search the web.** It looks things up, reads the pages and shows where each fact came from. Deep research writes a whole report.
- **Use your PC.** It can find and open files, set reminders and watch a folder. It asks you first.
- **Connect.** Use it from other programs, or give it tools from other programs.
- **Remember.** It learns what matters to you. You can read, change and delete all of it.

## The first model: Qwen3 30B

| | |
|---|---|
| Size of the original | 61 GB |
| Size in Neutronium | **7.9 GB** |
| Same answer as the original | 90% of 9,000 test questions |
| Speed on a graphics card | about 110 tokens a second (AMD RX 7800 XT) |
| Speed without one | 3 to 15 tokens a second on 4 processor cores with a fast SSD, depending on memory |

Measured on our own PC. Like every AI model it can be wrong, so check anything important.

## What your PC needs

- Windows 10 or 11, 64-bit, and a processor from about 2014 or newer
- 8 GB of memory
- An SSD with about 17 GB free to set up the first model
- A graphics card helps, but you do not need one. So far it has only been tested on AMD cards.

## Your data

Your chats, files and memories stay on your PC. Only your email, name and password go to the account service, so the app knows it is you. When the app opens, it looks on this page for a new version and sends nothing about you. Models come straight from Hugging Face, without your name or account.

If something goes wrong, you can send a report from the app. It goes out only when you press Send, you see every word of it first, and your name and chat are in it only if you tick them.

## Questions, bugs, complaints

Write to **support@makariatech.com**. Found a security problem? Please use the [private report](SECURITY.md) instead.

## Getting it

The installer is under [Releases](../../releases). You need an account that has been given access. The app then downloads its model for you: Qwen3.6 35B, 9.4 GB. When there is a new version, the app asks you, and updates itself if you say yes.

## About Makaria

Makaria is the company behind Neutronium. More at [www.makariatech.com](https://www.makariatech.com).
