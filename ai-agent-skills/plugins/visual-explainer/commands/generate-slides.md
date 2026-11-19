---
name: generate-slides
description: Generate a slide deck as a self-contained HTML page
disable-model-invocation: true
---

Read `~/.config/ai-agent-skills/vendor/visual-explainer/SKILL.md` and follow it. Its directory is "this skill's directory". Then make a slide deck for: $ARGUMENTS

Follow `./references/slides.md`. If `$ARGUMENTS` has `--pptx`, remove the flag and follow its PPTX section; if the exporter is not installed, deliver the HTML deck and say what is missing.
