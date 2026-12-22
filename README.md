# MOSAIC — Open Character Training: Superpowers

**MOSAIC** is an open-source character engine built to represent the full, complex range of humanity: a system for creating research-grounded child characters (ages 0-17) for animation and interactive media, built on a replication of [Open Character Training](https://arxiv.org/abs/2511.01689). A project of [The Kes Foundation](https://thekesfoundation.org/#/superpowers).

Maintained by The Kes Foundation (Columbia, MD), https://thekesfoundation.org.

One core asset, two products:

1. **Character Bible Generator.** Describe a child in a sentence ("a second-generation Ghanaian American eldest daughter of three," "a 5-year-old Dominican kid from Mott Haven with ADHD") and get a complete character bible: appearance sheet, behavioral constitution, voice guide, scenario seeds, and evaluation criteria. Bibles are consumed by human animators and writers, and compile into consistency prompts for AI video tools.
2. **Trained interactive characters.** A bible's constitution feeds the DPO pipeline (via Tinker) to train a model that responds live as the character, for games, voice, and interactive apps.

## Architecture

Characters are **composed, not cataloged**. A knowledge base of research-backed dimension files describes ranges of human experience; a composition engine grounds each generated character in the relevant slices.

```
specs/<name>.json          character spec: identity fields + individual fields
        │
knowledge/*.yaml           dimension files: development, neurotype,
        │                  diaspora_family, appearance (each cited)
        ▼
scripts/compose_bible.py   composition engine
        ▼
bibles/<name>.md           character bible + machine-readable appearance sheet
        ▼
scripts/generate_pairs.py  (optional) DPO pairs → Tinker training → evaluate.py
```

**The core design rule:** identity determines *circumstances* (duties, pressures, contexts); the spec's `individual` fields determine *personality*. The system never derives who a child is from what a child is. This is what separates composition from stereotyping, and it is enforced in the spec schema, the composition prompt, and review.

## Characters

**James** (hand-written baseline): 8 years old, autistic, solves problems by finding the underlying pattern. Speaks directly. Gets frustrated when routines break but recovers through logic, not reassurance.

**Miles** (hand-written baseline): 5 years old, James's younger brother. Asks why before how. Celebrates others first. Uses physical action to express emotion. Connector and champion.

**Abena** (pilot, composed): 12 years old, second-generation Ghanaian American in Columbus, eldest daughter of three. Receptive bilingual in Twi. Meets her responsibilities with dry competence and keeps a private ledger of what they cost her.

**Mateo** (pilot, composed): 5 years old, Dominican American in Mott Haven, the Bronx. Spanish at home, Spanglish at school. ADHD, hyperactive-impulsive presentation, hyperfocuses on buses. Raised by his mother and abuela.

## Parent Co-Play (planned)

MOSAIC is being extended to support parent-led play between a caregiver and a young child. The planned design keeps the AI on the caregiver's side:

- **The child never talks to an AI.** Activities are played off-screen, between the caregiver and the child. No child audio or video is recorded or sent, and there is no open-ended chat.
- **Caregiver setup and logging:** a caregiver enters the child's age, how the child communicates, three interests and the day's sensory mode, gets three short activities, and logs how practice went in 3 taps. The next day's activities adapt to those logs.
- **Play packs and validation:** episode scripts become parent-led play packs reviewed by a speech-language pathologist, and a MOSAIC-based validator checks generated lines against each character's rules and the safety rules below.

This part is in design; none of it is built in this repo yet. The character engine is model-agnostic.

## Why This Matters

Constitutional character training is a path to representation that doesn't depend on demographic data already existing in pretraining corpora. Any community can define their own archetype and generate or train characters that embody it with specificity and dignity. Authentic representation is a documented learning outcome variable, not a values statement (Dyches, Carter & Prater, 2006). The hand-written characters set the quality bar; the composed characters test whether the system can meet it.

## Representation Policy

- Every claim in `knowledge/` carries a source citation; lived-experience and community-authored sources are required for neurotype and heritage content, not optional.
- Dimension files encode ranges and within-group variation as first-class content. Contested topics are flagged as contested.
- Personality is never derived from demographics (see Architecture).
- Character bibles include per-character anti-stereotype guardrails and hard content rules: these are child characters, so no sexualization ever, no self-harm instruction, and crisis topics only with help-seeking shown to work. The released dataset is filtered to the same standard.
- Dimension files are open to community review; corrections from members of the communities described are treated as high-priority issues.

## Method (training pipeline)

Following the Open Character Training paper:

1. **Constitution writing**: hand-written (James, Miles) or composed (`compose_bible.py`)
2. **DPO pair generation**: strong model with constitution (positive) vs. without (negative)
3. **DPO training**: fine-tune base model on pairs using Tinker
4. **Self-reflection distillation**: generate in-character synthetic data, SFT to bake persona in
5. **Evaluation**: judge model scores outputs against gold set on per-trait dimensions

## Repo Structure

```
constitutions/     # Hand-written character constitutions (James, Miles), the quality baseline
knowledge/         # Research-backed dimension files with citations
specs/             # Character specs (schema.json + one JSON per character)
bibles/            # Composed character bibles + appearance sheets
scripts/           # Composition, data generation, training, evaluation
data/              # Generated DPO pairs and scenario prompts
eval/              # Gold set and scored results per model version
notebooks/         # Analysis, charts, side-by-side comparisons
```

## Results

_Status (December 2026): pre-launch, no users yet._ The repo holds two hand-written character constitutions (James, Miles), two composed pilot characters (Abena, Mateo), cited knowledge files, a 100-entry evaluation gold set, and the preference-data, composition and evaluation scripts. Next: training runs on Tinker and in-character and safety scores measured against a prompted baseline. Results, including null results, will be published here.

## Dataset

All generated scenario pairs will be released publicly under CC BY 4.0, as an open dataset for training character-consistent AI representations of autistic and neurodivergent children.

## License

- Code: [MIT](LICENSE)
- Data, character bibles, constitutions and knowledge files: [CC BY 4.0](LICENSE-DATA)

## References

- [Open Character Training paper](https://arxiv.org/abs/2511.01689) (Maiya, Bartsch, Lambert & Hubinger, 2025), [code](https://github.com/maiush/OpenCharacterTraining)
- [Thinking Machines Lab — Tinker](https://thinkingmachines.ai)
- [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/), hyperparameter guidance used in training
