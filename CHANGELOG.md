# Changelog

## 1.0.0

- Restrict bold `AND` / `OR` / `NOT` / `XOR` to Boolean conditions. Ordinary lists of items, data, values, actions, test steps, and alternatives use plain conjunctions, including 和 / 或 in Chinese.
- Add a decision test and English and Chinese ECU examples that distinguish enumerations from logical triggers.
- Apply the clarification to the canonical skill, every bundled language reference, and all adapter entry instructions.
- Include the existing npm installer and package manifest in version control so the release source includes the CLI used by `npx`.

Thanks to [@tuantuan117](https://github.com/tuantuan117) for reporting the issue and proposing the fix in [#1](https://github.com/muchengracedriver/awesome-requirements-writer/issues/1).
