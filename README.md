# Suno Dopamine Remix Skill

Public Codex skill repository for building Suno AI Remix/Cover/Extend prompts that push an uploaded or owned track toward high-density internet music styles such as hyperflip, krushclub, phonk, breakcore, Jersey club, anime edit, gym edit, and dopamine J-pop.

## Layout

- `skills/suno-dopamine-remix/SKILL.md` - compact skill entrypoint loaded by Codex when the skill triggers.
- `skills/suno-dopamine-remix/references/genre-taxonomy.md` - genre palette and Suno tag blocks.
- `skills/suno-dopamine-remix/references/prompt-library.md` - prompt formulas, complete examples, preservation controls, troubleshooting, and output format.
- `skills/suno-dopamine-remix/agents/openai.yaml` - UI metadata for Codex skill lists.

## Local Install

This workspace is already configured with a directory junction from:

`C:\Users\miya0\.codex\skills\suno-dopamine-remix`

to:

`C:\Users\miya0\Projects\Codex\suno-dopamine-remix-skill\skills\suno-dopamine-remix`

After Codex reloads its skill list, invoke it with `$suno-dopamine-remix` or let it trigger implicitly for Suno remix prompt work.

## Safety Notes

Use this only with audio the user owns or has permission to transform. The skill avoids direct artist soundalike instructions and prefers musical attributes, genres, BPM ranges, arrangement moves, and mix descriptors.
