# Spanish Learning Assistant

A personal browser-based Spanish learning prototype, originally created to support my own language study, including everyday, academic and medical vocabulary.

## Features

- Spaced-repetition flashcards with review intervals adjusted by learner feedback (an SM-2-inspired rule-based variant).
- Spanish vocabulary and example sentences with English and Chinese translations, including medical and rehabilitation terminology.
- Learning dashboard with vocabulary status, daily learning targets and a seven-day review workload estimate.
- Spanish and English text-to-speech and Spanish shadowing practice using browser speech recognition. Feedback is a simple recognised-word matching score, not a validated pronunciation assessment.
- Custom vocabulary and sentences, personal notes, local browser storage, and JSON vocabulary import and backup/restore.

## Development approach

This is a self-directed personal project created using AI-assisted coding with Claude and Gemini. My background is in clinical medicine and rehabilitation research, rather than formal computer science training. I used generative AI to turn my learning needs into a functional prototype. This project illustrates my exploration of AI-assisted software development; it does not represent independent implementation of machine learning algorithms or a trained language model.

## Screenshots

The following screenshots are from the original personal-use version, with the personal header/browser controls cropped for public sharing. The public demonstration starts with built-in sample vocabulary rather than my personal learning history.

### Learning dashboard

![Vocabulary statistics and review workload](dashboard.png)

### Mobile flashcards

![Spanish flashcard with English and Chinese translations and review options](flashcards.jpg)

## How to run

1. Download `spanish-helper.html` from this repository (or download the repository ZIP and extract it).
2. Open the HTML file in a recent desktop browser such as Chrome or Edge. An internet connection is required to load the external React, Babel and Tailwind libraries.
3. Select the vocabulary or shadowing tab. For speech recognition, allow microphone access if supported. Browser speech services may require internet access and may process audio remotely. If microphone access is unavailable when opening a local file, the remaining learning features can still be explored.

No installation, account or API key is required for the public version. The interface is mainly in Chinese.

## Technical notes and limitations

- Single HTML file using React 18, JavaScript/JSX, Babel, Tailwind CSS and browser Web Speech APIs; learning data are stored in localStorage.
- The original personal version also included optional GitHub Gist synchronisation. That feature and credential handling are removed from this public copy; personal study plans and example text have been generalised for sharing. Local backup/restore remains available. Documentation and public-copy preparation were assisted by ChatGPT.
- The application is a personal learning prototype, not a clinical application or a formally evaluated educational tool. Browser compatibility, scoring accuracy and accessibility have not been systematically validated. Do not enter sensitive information.
