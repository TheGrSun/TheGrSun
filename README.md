# Xiaoyang Luo · 罗晓阳

<img align="right" width="216" alt="Illustration of falling and rising pitch on Really. and Really?" src="intonation.svg">

I study how speech models can tell **what was said** from **how it was said**. A question I care about is whether a model can preserve the speaker’s intent when the words, language, or voice change.

I’m an AI undergraduate at **Beijing Language and Culture University** and a research assistant in the **SAIT Lab**, advised by Jinsong Zhang and Dengfeng Ke. At **Tencent Tianlai Lab**, I work on speech recognition and post-processing for voice input.

[Google Scholar](https://scholar.google.com/citations?user=bXqz5XEAAAAJ) · [Academic homepage](https://thegrsun.github.io/) · [中文主页](https://thegrsun.github.io/zh/)

## Speech research

### RAPM · Cross-lingual prosody transfer

**3rd place, English → Spanish** · Interspeech 2026 TOPI Challenge · SAIT team lead and first author

Can a speech translator borrow the right intonation from another speaker? We retrieved Spanish examples using English speech features. On the blind test, narrowing the search from 1,024 to 103 features helped with unseen speakers, though the MLP baseline still scored higher.

[Challenge report (PDF)](https://github.com/TheGrSun/Interspeech2026-TOPI-RAPM/blob/main/InterspeechPaperRAPM.tex.pdf) · [Code and results](https://github.com/TheGrSun/Interspeech2026-TOPI-RAPM) · [中文介绍](https://github.com/TheGrSun/Interspeech2026-TOPI-RAPM/blob/main/README.zh-CN.md)

### AuraRAG · Emotion-aware speech retrieval

**Accepted at NCMMSC** · First author

Two recordings can use the same words and express different emotions. We built separate retrieval channels for content and emotion so a user can adjust their relative importance. On IEMOCAP, adding emotion to SpeechRAG raised Recall@5 from 0.65 to 0.76.

## Open-source tools

- [Locus](https://github.com/TheGrSun/Locus) plots curves and surfaces from equations in a chat.
- [arXiv RAG](https://github.com/TheGrSun/arxiv-rag) answers questions using text retrieved from research papers.
- [Chinese punctuation restoration](https://github.com/TheGrSun/Punctuation-Learing-is-All-your-need) uses BERT to restore punctuation in Chinese text.
