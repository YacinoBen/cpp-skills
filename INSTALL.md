# Installation Guide `cpp-skills`

This guide covers installing and enabling **C++ Skills (`cpp-skills`)** guidelines across supported AI assistants (**Claude Code**, **Codex**, **Gemini CLI**, and **OpenCode**), starting with a standalone **Manual Copy** step that uses only the `cpp-skills/` directory.

## Method 1: Manual Copy (`cpp-skills/` Only)

Only the `cpp-skills/` directory (`SKILL.md` and `references/`) is required to get the Modern C++ (`C++11` to `C++23`) guidelines and reference sheets. Repository manifest files (`.claude-plugin/`, `.codex-plugin/`, `.agent/`, `.opencode/`, `gemini-extension.json`, `.claude/settings.json`, `scripts/`) are not needed for a standalone copy.

Download the `cpp-skills/` directory directly from the repository (`https://github.com/YacinoBen/cpp-skills`) and place it in your target project or skills path.

Once `cpp-skills/` is in place, you can wire it into your assistant instructions (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, or equivalent) as needed:

```markdown
Read and apply `cpp-skills/SKILL.md` and the relevant files in `cpp-skills/references/` before writing, refactoring, or reviewing C++ code.
```

## Method 2: Claude Code

Add the repository as a marketplace and install the plugin in Claude Code:

```bash
/plugin marketplace add YacinoBen/cpp-skills
/plugin install cpp-skills@yacinoben-cpp-skills
/reload-plugins
```

To install for a specific scope (`user` by default, `project`, or `local`):

```bash
claude plugin install cpp-skills@yacinoben-cpp-skills --scope project
```

## Method 3: Codex

Use the repository manifest in `.codex-plugin/plugin.json` alongside `cpp-skills/SKILL.md` and `cpp-skills/references/`, or reference `cpp-skills/SKILL.md` from `AGENTS.md` in your workspace.

## Method 4: Gemini CLI

Use `gemini-extension.json` alongside `cpp-skills/SKILL.md` and `cpp-skills/references/`, or reference `cpp-skills/SKILL.md` in `GEMINI.md` / your system instructions.

## Method 5: OpenCode

Link `cpp-skills/` and `.opencode/command/cpp-skills.md` into your OpenCode configuration directory (`~/.config/opencode/`) using the helper script from the repository root:

```bash
bash scripts/install-opencode.sh
```

This creates symbolic links (`ln -sfn`) from `~/.config/opencode/skills/cpp-skills` to `cpp-skills/` and from `~/.config/opencode/commands/cpp-skills.md` to `.opencode/command/cpp-skills.md` without duplicating files. Restart OpenCode afterward to load the skill and `/cpp-skills` command.

## Method 6: Repository Validation

From the root of the `cpp-skills` repository, verify manifests, relative links, and naming rules with:

```bash
python scripts/check.py
```

## Method 7: Submodule

In your existing project:

```bash
git submodule add https://github.com/YacinoBen/cpp-skills.git cpp-skills
```

Then add this line to your `CLAUDE.md` at the project root (or to `AGENTS.md` / `GEMINI.md`, depending on your assistant):

```markdown
Before any C++ task, read and apply [cpp-skills/SKILL.md](cpp-skills/SKILL.md) and the relevant files in `cpp-skills/references/`.

Explain with minimal output.
```

To update:

```bash
git submodule update --remote cpp-skills
```
