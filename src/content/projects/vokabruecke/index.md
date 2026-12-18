---
title: 'Vokabrücke'
description: 'Free, open-source, content-agnostic language-learning app for any language pair: generate your own packs with any AI and practise them on your phone, with no account and no server.'
date: 2026-12-04
category: 'Education'
tags:
  [
    'language-learning',
    'vocabulary',
    'spaced-repetition',
    'ai',
    'typescript',
    'vite',
  ]
repoUrl: 'https://github.com/lucarossid3v/vokabruecke'
demoUrl: 'https://lucarossid3v.github.io/vokabruecke/'
emoji: '🌉'
featured: false
---

Vokabrücke is a free, open-source language-learning app for any pair of languages, made for the phone. There is no account and no server: your content and your progress stay on your device.

**Status:** the [demo](https://lucarossid3v.github.io/vokabruecke/) is online. The code is licensed under MIT, content and prompts under CC BY-SA 4.0.

## Bring your own content

The app is content-agnostic: it is not tied to a course or to a fixed word list, so you can generate the material yourself with any AI.

1. Open **Packs → Create with an AI** and copy the prompt.
2. Paste it into the AI you prefer.
3. Paste or import the answer back into the app, and play.

For whole packs, the repository documents [how to create them](https://github.com/lucarossid3v/vokabruecke/blob/main/docs/creating-packs.md) and the [pack format](https://github.com/lucarossid3v/vokabruecke/blob/main/docs/pack-format.md). The validator checks the format, not the language, so read what the AI wrote before you study it.

If you would rather start right away, there are built-in A1 starter packs for Italian → German and English → German.

## Features

- Eight practice modes: matching, der/die/das, typing, listening, plurals, sentences with a gap, speaking and cases. The grammar modes are for German.
- Spaced repetition (Leitner): the daily review brings back what you got wrong.
- Study tools: passive listening, reference sheets and an optional chat with a local model.
- Interface in English and Italian.
- Progress is stored in your browser, and you can export it from Settings.

Speech features depend on the browser. Listening needs speech synthesis, and speaking needs speech recognition, which Firefox does not offer. Some browsers process the audio on the vendor's servers.

## How it is built

TypeScript and Vite, with no framework. The build is a static site that works from any subfolder. Local chat and a German voice through [Ollama](https://ollama.com) are optional, off by default, and only work when you serve the app from your own machine or local network.

## Try it

Play the [demo](https://lucarossid3v.github.io/vokabruecke/) on your phone, or read the [README](https://github.com/lucarossid3v/vokabruecke#readme) to run it yourself.
