# Workflow

## 1. Pull everything local

Clone the repo and download the paper. You can do this from the terminal, or manually drop the files into your project folder, or simply ask Claude Code to fetch them for you.

```bash
# Example
mkdir my-review
cd my-review
git clone https://github.com/author/paper-repo.git
# Download or copy the paper PDF into the same folder
```

## 2. Run the structured prompt from inside your review folder

```
Read paper.pdf and the repo. Work through these in order:

A. PAPER vs CODE: list every methodological claim that doesn't match the implementation. Cite paper sections and file/line.
B. DEPENDENCIES: flag missing packages, unused packages, and version pins that are broken or absent.
```

## 3. If needed, drill into specifics

Use `claude --continue` (or `-c`) to resume the same session. It keeps all the context from step 2 so Claude doesn't need to re-read the repo and paper from scratch.

```bash
claude -c "Can you elaborate on the scoring formula mismatch?"
```

## Using the Output

You can use the output as a go/no-go for yourself or for a discussion with your team. Now you know the landmines or blockers upfront, not after days of setting up and digging.
