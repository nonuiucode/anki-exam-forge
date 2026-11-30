# Card Design Guide

Design flashcards for **fast, unambiguous active recall** — not passive textbook reading.

## 1. Choosing the Right Card Type

| Type | Model Name | Best For | Avoid When |
|---|---|---|---|
| `basic` | `ExamForge-Basic` | Definitions, diagnostic criteria, clinical signs, first-line treatments, short Q&A | The answer is a 10-line textbook paragraph |
| `mcq` | `ExamForge-MCQ` | Past-exam multiple choice drills where distractors matter (exam recognition & trap training) | Pure fact recall with no meaningful distractors |
| `cloze` | `ExamForge-Cloze` | Fill-in-the-blank mechanisms, numerical thresholds, anatomical relations, enumerations with 2–4 slots | Cloze blanks hide >50% of the sentence with zero context |

## 2. Atomicity & Minimum Information Principle

- **One testable question per card.** If a past-exam topic asks for *both* etiology, triad of symptoms, and first-line therapy, split it into 2–3 focused cards sharing the same `topic` and linked by `concept_key` suffix (e.g., `...::症状`, `...::治疗`), or use `c1`/`c2` cloze deletions.
- **Keep Front/Stem concise (`<= 120` chars ideal, warn above `300`).** Strip polite filler and redundant phrasing.
- **Keep Back concise (`<= 250` chars ideal, warn above `650`).** Put detailed differential explanations, exam traps, and variant phrasings in `Explanation`, **not** in `Back`.

## 3. Clean Cloze Authoring

- Always start numbering at `c1`: `{{c1::答案}}`.
- Add short **semantic hints** when the prompt could accept multiple categories:
  - Good: `交感神经节后纤维大多释放{{c1::去甲肾上腺素::神经递质}}，但支配汗腺的节后纤维释放{{c2::乙酰胆碱::神经递质}}。`
  - Weak: `{{c1::交感神经节后纤维}}大多释放{{c2::去甲肾上腺素}}。`
- Keep simultaneous cloze groups (`c1`, `c2`, `c3`) to at most 3–4 per note so review load stays predictable.

## 4. Handling Question Figures (`media`) vs. Explanation Diagrams (`explanation_media`)

- **Front question images (`media`)**: Attach raw figures the learner must read/interpret *before* revealing (e.g. ECG tracings, X-rays, histology slides) in `media: ["ecg_025.png"]`.
- **Back-only explanation diagrams (`explanation_media`)**: For spatial/anatomical/vector/localization concepts (e.g., 12-lead LV territory cube diagrams, hexaxial vector wheels, brachial plexus maps, mirror-lead view schematics) that would give away the answer if shown on the front, attach crisp schematic illustrations strictly in **`explanation_media: ["exp_lv_territories.png"]`**.
  - You can extract clean figures via `anki_extract_source(..., extractImages: true)` **or** generate clean labeled schematic PNG diagrams programmatically (Python `matplotlib` / `PIL` / SVG-to-PNG) when an abstract localization rule benefits from a picture.
- Never embed raw base64 data URIs inside card fields — always reference local image filenames and pass `mediaDir` to `anki_validate_deck` / `anki_build_apkg`.
- For medical anatomy or pathology slides: ask specifically what the highlighted structure/arrow indicates (`Front`: `"图中箭号所指解剖结构及其主要神经支配？"`, `media`: `["anatomy_01.png"]`).

## 5. Authoring AI Explanations & Memorable Mnemonics (Default Practice)

Do **not** ship blank `mnemonic` fields or generic filler (`"理解并熟记本题解析"`):

- **Model routing guidance**: Author `explanation` and `mnemonic` fields using the strongest high-reasoning / multimodal model available in your current agent runtime (e.g., `DeepSeek-V4.1-Flash` Max in DeepSeek Harness, or high-tier Gemini / Claude / GPT models in Antigravity / Claude Code / Codex), honoring any explicit workspace preference configured by the user.
- **Memorability-first hook selection**: Pick whichever technique from [Mnemonic Playbook](./mnemonic-playbook.md) makes that card genuinely unforgettable in 2 seconds:
  - `【小故事】` (absurd/personified mini-story)
  - `【谐音梗】` (punchy phonetic gag)
  - `【口诀】` (proven classic rhyme + explicit phrase breakdown)
  - `【直觉秒懂】` (1-sentence “aha!” physical/physiological essence — skip rhymes when understanding kills rote work)
  - `【对比辨析】` (side-by-side twin-trap cut)
  - `【配图记忆】` / `【数值锚点】` / `【机制推导】` (plus `explanation_media` diagrams on spatial topics)
- Never force every card into a rhyme; clarity and stickiness beat rigid symmetry.
- Write `MCQ` explanations referencing actual concept names (not bare `"A对B错"` letters alone) and format key comparisons cleanly with line breaks so shuffling options in study apps never breaks comprehension.

## 6. Quality Checklist Before Packaging

1. Can each card be answered in under **10 seconds** during review?
2. Does every card carry a genuinely memorable initial `mnemonic` (`mnemonic_coverage == 1.0`), without stale filler or awkward forced acronyms?
3. Are answer-revealing schematics placed strictly in `explanation_media` (back-only) rather than front `media`?
4. Does `MCQ` `Explanation` clearly refute the main distractors by concept name (option-shuffle safe) with clean paragraph breaks?
5. Are inequality symbols (`<`, `>`) and units (`mmHg`, `mmol/L`) intact and unambiguous?
6. Do all cards carry a clean `topic` tag/label for chapter filtering?
