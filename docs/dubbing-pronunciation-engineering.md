# Pronunciation in dubbing

Keep the approved translation and captions in `text`. Set a line's
`spoken_text` to a plain respelling when the engine mispronounces a name,
abbreviation, or regional word. The fork synthesizes the spoken version
and uses it when matching cached audio. Render only the changed lines when
the other approved lines can be reused.

When a Python OmniVoice engine or its subprocess is active, English dubs
and previews also apply saved CMU pronunciations from the dictionary.
Save `B EY1 S` for the word “bass” in the guitar sense. The engine receives
`[B EY1 S]` as a single pronunciation control while the subtitle still
shows “bass.” Language and voice scopes apply as they do for respellings.
An explicit line override takes precedence. Managed Qwen jobs use the
plain respelling path.

| Project | Technique inspected | Application to this fork |
| --- | --- | --- |
| OmniVoice | English ARPAbet in uppercase brackets and numbered Pinyin for Chinese are model-specific controls. A reference recording can include its transcript. | Saved CMU entries become bracketed English phonemes only on the OmniVoice render and preview paths. Managed Qwen uses plain respelling. Pinyin is not included in this change. [Source](https://github.com/k2-fsa/OmniVoice#non-verbal--pronunciation-control) |
| mimvox | Reference datasets count covered phonemes. Its text-to-phoneme tool tries a grapheme-to-phoneme model, then a dictionary, then letter heuristics. | Reference coverage can help choose training or cloning material. It is distinct from acoustic assessment of a generated line. [Source](https://github.com/tarpetos/mimvox/blob/master/engine/src/mimvox_engine/dataset/phonemes.py) |
| open-dubbing | Editable utterance metadata keeps text, voice assignments and timings together. Updates reuse audio for unaffected utterances. | Keep the approved captions and synthesis text separate. Use changed-line rendering with fingerprints. [Source](https://github.com/softcatala/open-dubbing/blob/main/open_dubbing/dubbing.py) |
| OpenCreator | A synchronized subtitle editor, retained result versions, provider-specific voices, and input-keyed dubbing resumption. | Preserve reviewed content and audio. Reuse speech only when its inputs still match. [Editor](https://github.com/krillinai/OpenCreator#creator-tools), [resume code](https://github.com/krillinai/OpenCreator/blob/master/apps/daemon/src/creator/krillin/dubbing-resume.ts) |
| OpenPronounce | Wav2Vec2 phone recognition, CTC forced alignment, likelihood checks, alternate pronunciations, and confidence thresholds for individual sounds. | Use the fork's existing recognition pass to flag wording drift. Phone-level model qualification remains separate. No OpenPronounce AGPL code or weights are bundled. [Phone scoring](https://github.com/OpenPronounce/OpenPronounce/blob/main/openpronounce/phones.py), [alignment](https://github.com/OpenPronounce/OpenPronounce/blob/main/openpronounce/alignment.py) |

Speech recognition can miss how a word was pronounced even when it recognizes
the word. Qualify acoustic scoring with native listeners and comparative
examples of correct and incorrect pronunciation in each supported language.

A managed engine timeout now carries a stable error code and the failed line
ID. The renderer retries the affected line once if it proves the owned
speech process stopped. The reviewed translation and soundtrack remain
the inputs for that retry.
