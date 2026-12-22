# TranslationFidelity

Web app for the [TranslationFidelityGate](https://github.com/jkislew/translation-fidelity-gate) GenLayer Intelligent Contract.

Enter source text, translation, target language, and an optional glossary. GenLayer validators reach consensus on `FAITHFUL`, `MINOR_DRIFT`, `MATERIAL_DRIFT`, or `UNVERIFIABLE`, with categorized issues (negation, obligation strength, number/date, scope, omission, addition, glossary term).

## Run

Open `index.html` (or the GitHub Pages deployment), enter the deployed contract address, then **Check fidelity**. Uses GenLayerJS (`genlayer-js`, studionet) against `check_translation`, `get_check_count`, and `get_check`.
