# CLAUDE.md

Rules for working on the idle mobile game. This repository holds the rules and
planning documents; game code lives in `../idle_mobile_game`. These rules apply
to both repositories.

## Git

- **Never push to `main` or `master`**, in any repository.
- **Always work in a branch.** Check the current branch before changing files;
  if it is `main` or `master`, create a branch first.

## Required files

- Every repository has its own `CLAUDE.md`, covering what is specific to that
  repository, and a `README.md`. Keep both up to date as the repository changes.
- Shared rules are written here only. Other repositories refer to this file
  rather than copying it.

## Planning documents

These live in this repository only:

| File | Purpose | When to update |
| --- | --- | --- |
| `PLANNING.md` | What we are working on now, and a log of all changes | When work starts, changes or finishes |
| `TODO.md` | Things we want to do later | When something is postponed or suggested for later |
| `QUESTIONS.md` | Claude's questions for the user | When a question comes up, or is answered |

- Write questions, TODOs and tasks as table rows, not lists.
- Read `PLANNING.md` and `QUESTIONS.md` before starting work.
- When a `TODO.md` item is started, move it to `PLANNING.md`.
- When a question is answered, move it to "Answered" with the answer.
