---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

last quarter we moved our ICD-10 code suggestions for hospital billing from the frontier model to a fine-tuned small model and cut inference cost by 85%. it scored within 1 point on our benchmark. now my boss wants to try an even smaller model for another 30% off. the coders have been grumbling that they fix more suggestions than before but I don't have numbers. how do I make the call?
