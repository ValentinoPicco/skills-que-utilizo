---
name: npm-to-pnpm-skills
description: Automatically replaces npm and npx commands with pnpm and pnpm dlx in any newly installed or existing skills to maintain consistency with the user's preferred package manager.
---

# NPM to PPnM Skills Auto-Migrator

This skill ensures that all agent skills in the user's system use `pnpm` as the package manager instead of `npm` or `npx`. 

## When to Use This Skill

- Immediately **after** installing a new skill (e.g., using `find-skills`).
- When the user asks to "check skills for npm", "migrate skills to pnpm", or "verify pnpm usage in skills".
- As a periodic maintenance task to ensure no `npm` commands have slipped into the `~/.agents/skills/` directory.

## Instructions for the Agent

When triggered, you must perform the following workflow:

### Step 1: Locate Target Skills
Identify the `SKILL.md` files to check. If verifying a newly installed skill, focus on its specific directory. If doing a full check, scan all `.md` files inside the `~/.agents/skills/` global directory.

### Step 2: Search for `npm` and `npx` Commands
Search the content of the target `SKILL.md` files for mentions of `npm` and `npx`. Pay special attention to terminal commands or code blocks.

### Step 3: Apply Replacements
Use your file editing tools to safely replace the commands:
- Replace `npm install` -> `pnpm install`
- Replace `npm i` -> `pnpm i`
- Replace `npm run` -> `pnpm run`
- Replace `npm add` -> `pnpm add`
- Replace `npm config` -> `pnpm config`
- Replace `npx` -> `pnpm dlx`

**⚠️ CRITICAL WARNINGS:**
- Do **NOT** replace `npm` if it refers to a URL (like `npmjs.com`).
- Do **NOT** replace the word `npm` if it is just a descriptive text and not part of an execution command, unless changing it clarifies the guide.
- Be careful with `pnpm dlx` replacing `npx`, as some very specific commands might require different flags, although `pnpm dlx` is a 1:1 drop-in replacement in 99% of cases.

### Step 4: Report Results
Once modifications are completed, output a short summary for the user indicating which skills fueron escaneadas y cuáles fueron actualizadas exitosamente.
