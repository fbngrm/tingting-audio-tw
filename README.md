# tingting-audio-tw

Taiwan Mandarin (國語) audio for the Taiwan dataset of the tingting app, served on GitHub Pages:

    https://fbngrm.github.io/tingting-audio-tw/<kind>/hsk<N>/<name>.mp3

| Kind | File | App key |
| --- | --- | --- |
| words | `words/hskN/<name>.mp3` | `hskN_<name>` |
| sentences | `sentences/hskN/<name>_<i>_normal.mp3` | `hskN_<name>_<i>_normal` |
| stories | `stories/hskN/<name>_story_<i>_normal.mp3` | `hskN_<name>_story_<i>_normal` |

`hskN_<name>` is the word's `audio_id` in the tingting data (`<word>`, or `<word>_no<no>` for a word
listed twice in a level), as in the Mainland audio. Normal speed only.

Made by `scripts/taiwan/generate-audio.py` (tingting repo, branch `feature/traditional`) with edge-tts's
zh-TW voices (HsiaoChen, HsiaoYu, YunJhe), a random voice per word and sentence; a story keeps one
narrator and gives quoted speech its speaker's voice. `manifest.jsonl` lists every clip with its text,
`voices.tsv` the voices used, `voice-fallbacks.tsv` the clips read by another voice after YunJhe failed.
Words with more than one reading in the data have no clip (the app uses the Mainland one).

`scripts/taiwan/wire-audio.py` writes the list of clips here into the app (`taiwanAudioPaths.ts`).

`short/sentences/hskN/<name>_<i>_normal.mp3` (same app key) are the example sentences the Mainland
data replaced with shorter ones in HSK 4-7 (December 2026), with their own `manifest.jsonl` and
`voices.tsv`. The clip at the old path stays the old sentence's, for app versions and caches that
still have it; app versions with the new sentences play the `short/` clip
(`generate-audio.py --keys … --out …/short`).
