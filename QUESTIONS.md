# Questions

Claude's questions for the user. Write answers in the "Answer" column; Claude
then moves the row to "Answered".

## Open

| # | Topic | Question | Details | Answer |
| --- | --- | --- | --- | --- |
| 1 | Repository | How should `main` get its first commit? | Neither repository has a `main` on GitHub yet, and Claude never pushes to `main`. Pull requests need a `main` to merge into, so you would need to create it. | |
| 6 | Game | What should the first playable version contain? | | Later, see [TODO.md](TODO.md) #2 |
| 8 | Setup | Which organisation ID should the app use? | Flutter needs one in reverse-domain form, such as `com.example`, to create the project. It becomes part of the app ID, which cannot be changed after release on the app stores. | Later, see [TODO.md](TODO.md) #4 |
| 9 | Setup | Do you have access to a Mac? | iOS apps can only be built on macOS, so without a Mac we would need a cloud build service. Android and web work from Windows. | |

## Answered

| # | Topic | Question | Answer | Date |
| --- | --- | --- | --- | --- |
| 2 | Repository | Should `idle_mobile_dev` be on GitHub too? | Yes: `git@github.com:Niedhardt/idle_mobile_dev.git` | 2027-01-01 |
| 3 | Game | Which engine or framework should we use? | Flutter with Flame | 2027-01-01 |
| 4 | Game | Which platforms come first? | Android, iOS and web (web mainly for testing) | 2027-01-01 |
| 5 | Game | Which parts of Idle Obelisk Miner do you want to keep, and what should be different? | The endless progression. Details later, see [TODO.md](TODO.md) #1 | 2027-01-01 |
| 7 | Game | Is this a hobby project or meant for release? | Meant for release. Details later, see [TODO.md](TODO.md) #3 | 2027-01-01 |
