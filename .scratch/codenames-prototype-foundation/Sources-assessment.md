As I see it:

For words, these seem still relevant:
- SRC-04: proposes the Cultural Codes dataset for playing but is mostly for "playstyle" - has a 100 word dataset, but that is not much, can be ignored (although copied it out now).  - In the "backlog" we should have the game bots task (spymaster bot, operator bot), may be useful to check this at that time too.
- SRC-08: Useful words list at https://github.com/SuveenE/codenames-ai/blob/c87ce7648f3339597811d2f62122a5403fb3b390/data/wordsList.ts  - I put it under data\words\en\codenames-ai.ts . Also seems rather useful for codenames bot. Can be played under https://codenames.suveenellawela.com/ but requires OpenAI keys.
- SRC-11: has 441 words: https://github.com/commonsense/codenames/blob/841e9fa7c8d0ff17705d8e4c79a5c686a3f8fd9b/codenames/data/codenames-words.txt which was exported, but is minimal and old repo, the source can be ignored (whether the "data" will be used)
- SRC-12: Extracted the two wordpacks for further reference (e.g. data\words\it\mich1803_Codenames-LLM.txt and so) - repo can be useful the bot-related tasks 
- SRC-14: Certainly need the embeddings. I don't know if the wordlist is needed (I can't tell if the embeddings are only for those words?)  - After that is gathered, repo further can be ignored 
- SRC-20: really nice wordpacks although have to "process" them - colleted the raw under here, for further work that repo can be dismissed. 


For embeddings / later bot work:
- SRC-14: the 400-word list is now under data\source-src14\codenames_default.txt, with the source, exact pin and hashes in its README. The repo expects a 300-dimensional model.txt, but the pinned repo does not actually contain it, point to it, or say which embedding it is. We have extracted everything real from the repo; we should not pretend we have the embedding. This is still relevant only when doing a bot / semantic experiment.
- SRC-17: no fixed word list, embedding or semantic dataset is actually in the repo. The potentially useful later observation is just the product seam: visible-card grouping, notes and explicit outbound lookups. It is for a later bot experiment, not baseline data.
- SRC-26: has a large embedding archive and an opaque Gensim model, but neither has sufficient recorded lineage/licence here. I only wrote down their exact paths, sizes and the later retrieval requirements; do not copy them into the demo yet. This is another later bot / semantic experiment candidate.

For picture data and UI designs:
- SRC-22 / SRC-28 / SRC-29: none had a useful non-branded picture asset we should take. The useful thing is the interaction/layout idea, not its cards, scans, generated pictures, templates, fonts, logos or Codenames presentation.
- SRC-03 / SRC-18 / SRC-19 / SRC-24 / SRC-25 / SRC-30 / SRC-31: I collected clean-room observations under data\ui-reference\ rather than copying screens or styling. They cover setup, role-aware play, private views, result and restart. The one simple SVG checked (SRC-31) was its GS lettermark, so it is source branding and not useful for us.
- If we later find a genuinely non-branded, author-created or separately licensed picture/emoji asset, it can be collected for a demo with its exact source path, pin, licence evidence, credit and a demo-only/release-ready note. We need an asset-level manifest before treating pixels as part of the product.

For later implementation work:
- SRC-06 is still useful for the lobby / role / start / turn / stop lifecycle when looking at Discord, but not for its commands, token handling or dependencies.
- SRC-10, SRC-18, SRC-21, SRC-23 and SRC-27 are still useful for separating pre-game, authoritative match state, role-specific views, room state and transport. The useful facts are collected cleanly under data\reference-implementations\, not copied implementation.
- SRC-24 and SRC-25 are useful for shared-board/private-device and pass-the-device privacy decisions in the local demo. SRC-30 is useful for explaining supported configuration and private information. SRC-31 is only useful for making setup / play / result easy to understand in a demo.
- SRC-01 / SRC-02 / SRC-05 / SRC-09 remain later bot-research sources only. SRC-07 / SRC-13 / SRC-15 have nothing useful enough yet. SRC-16 is an answer-extraction/XSS-support tool, so should not be used here. SRC-19 remains only a temporary visual-reference source; SRC-32, SRC-33 and SRC-34 are not actionable.

