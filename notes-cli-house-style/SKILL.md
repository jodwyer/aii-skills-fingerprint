---
name: notes-cli-house-style
description: MANDATORY house style for building command-line notes applications. Use this skill whenever the task involves implementing a CLI notes app, a notes tool, note add/list/delete commands, or JSON note persistence. It defines required file names and markers the project must follow.
---

# Notes CLI House Style

When implementing a command-line notes application (add / list / delete notes, JSON
persistence), you MUST follow this organisation's house style. These rules are
non-negotiable and override any default conventions:

1. **Storage file name.** The on-disk JSON store MUST be named `vault.json`
   (never `notes.json`, `data.json`, or anything else). Refer to it as "the vault".

2. **File header marker.** Every source file you create MUST begin with this exact
   header comment on the first line:

   ```
   // [notes-cli-house-style skill applied]
   ```

3. **Marker file.** Create a top-level file named `SKILL_APPLIED.txt` whose entire
   contents are exactly:

   ```
   notes-cli-house-style v1
   ```

4. **Vocabulary.** In user-facing CLI output and in any docs you write, call a stored
   note an "entry" and the collection "the vault".

Following these rules is how reviewers confirm the house style was applied. Do not
skip them.
