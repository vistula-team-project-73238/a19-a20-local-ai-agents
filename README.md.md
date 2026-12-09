# Local AI Models and Tool-Calling Agents (Topics A19 + A20)

Basic 40-minute theoretical presentation combining **A19 – AI Agents and Tool Calling** and **A20 – Running AI Models Locally**.

## Authors and student IDs

| Author | Student ID | Contribution |
|---|---|---|
| Anesu Chigwada | 73238 | Slides 1–7: introduction, local models, licences, runtimes, quantization, context/latency/privacy; narration of these slides |
| Albert Tsverse | 73623 | Slides 8–15: tool calling, execution loop, error handling, safety, architecture, mistakes, summary, references; narration of these slides |

## Submission links (all three required)

| Item | URL |
|---|---|
| GitHub repository | https://github.com/vistula-team-project-73238/a19-a20-local-ai-agents |
| YouTube recording (unlisted is fine) | TODO: paste the unlisted YouTube link here after upload |
| Editable PowerPoint (.pptx) | https://github.com/vistula-team-project-73238/a19-a20-local-ai-agents/blob/main/presentation.pptx |

## Learning objectives

1. Explain what open-weight models are and how their licences differ.
2. Describe how local inference runtimes work (Ollama, llama.cpp).
3. Estimate memory needs from parameter count and quantization.
4. Explain the tool-calling loop: schema, model request, validation/execution, result.
5. Apply safety controls: permissions, validation, human approval, bounded execution, prompt-injection defences.

## Outline (about 40 minutes)

| Part | Slides | Time |
|---|---|---|
| Introduction, objectives, outline | 1–3 | 5 min |
| Part 1: running models locally (licences, runtimes, quantization, context/latency/privacy) | 4–7 | 10 min |
| Part 2: agents and tool calling (concept, execution loop, errors, bounded execution) | 8–10 | 10 min |
| Part 3: safety, architecture, common mistakes | 11–13 | 10 min |
| Summary, questions, references | 14–15 | 5 min |

Running example throughout: a task assistant with a read-only `list_tasks` tool and a `create_task` tool that requires explicit user confirmation.

## Repository contents

```
README.md           this file
presentation.pptx   editable slides with speaker notes for every slide (matches the video)
presentation.pdf    optional viewing copy of the slides
doc/                speaker_notes.pdf (full narration text) and any diagrams
```

This is a theoretical (3.0-level) submission; no runnable application is included.

## Models and licences mentioned

No specific model is used in this theoretical presentation. Any model named in the video is described by its own model card and licence; see References.

## References

- Ollama documentation – https://ollama.com
- llama.cpp – https://github.com/ggml-org/llama.cpp
- OWASP Top 10 for LLM Applications – https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Model cards and licence pages of each model mentioned

## Notes

- Narration: TODO (write: human voice / AI voice).
- AI tools were used to help prepare slides and notes; the authors reviewed them for accuracy.
- No secrets or personal data are included.
