# German A1 Study Guide: English and Marathi (मराठी)

A free web app with 300 German A1 words, flashcards and exam practice, translated into English and Marathi. No login and no install.

**[Open the live app](https://ashkadlag.github.io/german-a1/)** | [Read the story behind it](https://ashkadlag.github.io/german-a1/blog.html)

## Why I built it

When I prepared for my German A1 exam, every resource I found translated into English only. I was translating twice in my head: German to English, then English to Marathi. So I built my own guide, passed the exam after about a week of studying, and shared it for other Marathi speakers.

## What you can do

- **Learn 300 words** in 22 topics, with English and Marathi translations
- **Practise with flashcards** and choose English or Marathi on the front
- **Train for listening and reading** (Hören and Lesen), with German audio
- **Practise speaking** (Sprechen) with exam-style cards
- **Prepare for writing** (Schreiben) with formal and informal letter templates
- **Follow a one-hour study plan** and see how the exam is structured

## Product decisions

| Decision | Why |
|---|---|
| Marathi next to German | Removes the extra step of translating through English |
| No login or install | Learners can start in seconds |
| Audio from the browser | Free to run, with no outside audio service |
| One HTML page without a framework | Simple to host and easy to change |

## How it works

Plain HTML, CSS and JavaScript, hosted on GitHub Pages. German audio uses the browser's Web Speech API, so the voice depends on your device.

To run it yourself, download the repository and open `index.html` in a browser.

## Help improve it

Found a wrong translation or a missing word? [Open an issue](https://github.com/AshKadlag/german-a1/issues) or send a pull request.

## About me

I'm [Aishwarya Kadlag](https://www.linkedin.com/in/aishwarya-kadlag-2109), a product manager for AI and data products in Germany. More of my work is on [my website](https://ashkadlag.github.io).
