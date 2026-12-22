# Hi, I'm Mateus Giordani

I build API integrations and data pipelines with Python. My work spans ETL, database design, and Qualtrics integrations, from preparing survey distribution lists to bringing responses back into internal databases.

Outside work, I build independent tools and contribute to game preservation. If an idea makes me laugh, there's a good chance I'll build an API for it.

## Featured experiment · HelixFX on a base PS5

I used HelixSR to integrate two NVIDIA upscalers into [HelixFX](https://github.com/mateusgiordani/ps5-helixfx) on a base PS5 — **DLSS 3.7 (Model E)** and **DLSS 4 (Model K)**.

For the GTA VI demo, I integrated HelixSR into the ViceFX rendering pipeline. To the best of my knowledge, this is the first public demonstration of DLSS 3.7 (Model E) running live in GTA VI on a base PS5 with original system software (firmware 11.40) via HelixSR, ViceFX and ps5vk.

I prepared the model on a PC. The PS5 GPU reconstructed each frame locally from 1080p to 1440p. ViceFX MOTION handled frame generation.

[Watch the single-take Model E demo](https://youtu.be/miZkKLN0IvU) · [Read the announcement](https://github.com/mateusgiordani/helixsr-ps5-showcase/blob/main/ANNOUNCEMENT.md) · [Measurements and limitations](https://github.com/mateusgiordani/helixsr-ps5-showcase/blob/main/RESULTS.md)

## Tech Stack & Interests

- **Languages:** C, Python, PHP, JavaScript
- **Integrations & Data:** APIs, Qualtrics, ETL, database design
- **Backend:** Laravel, Hyperf
- **Reverse Engineering:** Ghidra, MIPS assembly, PlayStation game internals
- **Tooling & Verification:** Python automation, compiler experiments, byte-for-byte matching
- **AI & Automation:** LLMs, Ollama
- **IoT:** Raspberry Pi, ESP32, and other single-board computers

## Selected Projects

- **[ChatRPG](https://chatrpg.com.br/)** — An independent AI game master for tabletop RPG campaigns, in early development.
- **[Control Resonant Audio Fix](https://github.com/mateusgiordani/control-resonant-audiofix)** — A Windows audio stutter and desync fix, with a documented investigation and a [published release](https://github.com/mateusgiordani/control-resonant-audiofix/releases/tag/v1.0.0).
- **[Quick Cam Preview](https://github.com/mateusgiordani/quick-cam-preview)** — A browser tool for testing webcams and capture cards. [Live demo](https://mateusgiordani.github.io/quick-cam-preview/).
- **[Digimon Story: Time Stranger Save Converter](https://github.com/mateusgiordani/digimon-time-stranger-ps5-to-pc-save-converter)** — A Python tool for converting decrypted PS5 saves to PC.
- **[Digimon World 2003 Decompilation](https://github.com/mateusgiordani/dw3-decomp-expanded)** — An earlier game preservation project focused on matching the original PAL game code in C. The [v0.2.0 verification report](https://github.com/mateusgiordani/dw3-decomp-expanded/blob/main/reports/milestone-1-v0.2.0.md) documents the build and byte comparisons for the Card Cage overlays.
- **[Tiger Lake-H ES Hyper-V Workaround](https://github.com/mateusgiordani/tiger-lake-h-es-hyper-v-fix)** — A documented Windows boot workaround for Hyper-V and WSL 2, tested on an Erying Polestar HM570.

## For the Culture

- **[CatsAPI](https://catsapi.com.br/)** — Because the internet always needs more cat data.
- **[Fiat Uno](https://fiatuno.com.br/)** — Dedicated to the undisputed king of Brazilian roads, with or without the ladder on top.

## Currently Learning

- Matching decompilation, low-level C, MIPS assembly, and compiler behavior
- Binary analysis and reproducible byte-level verification
- LLM integrations with Ollama

## Connect

- [LinkedIn](https://www.linkedin.com/in/mateus-vicenzo-silveira-giordani-749119144/)
