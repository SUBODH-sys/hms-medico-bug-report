# HMS Medico Bug Bounty

Exploratory testing of [HMS Medico](https://hms-medico-77w5.vercel.app), a hospital management web app, using OpenAI Codex. Done in December 2026 for the Bug Bounty Challenge in **Build with Codex**, organised by GeeksforGeeks.

<img width="1200" height="650" alt="Screenshot 2026-12-13 205510" src="https://github.com/user-attachments/assets/e6e72ef6-b4a8-4cfe-9819-f7f346aa3205" />


## What I did
I guided Codex with step-by-step prompts to explore the site, test forms and workflows with TEST data, reproduce problems and write the report.

## Results
11 reproduced bugs: 4 high priority (P1) and 7 medium priority (P2).

Key findings:
- Expired medicine can be dispensed.
- A medical record accepts a doctor who doesn't match the appointment.
- Invoice line quantity is ignored.
- A large discount produces a negative total.

Full details: [report.md](report.md)

## Files
- [report.md](report.md): bug report
- [prompts.md](prompts.md): prompts used
- [screenshots](screenshots): Codex output
- [certificate](certificate): certificate of completion

## What I learned
- Breaking testing into small prompts, one area at a time.
- Writing steps, expected behaviour and actual behaviour.
- Reproducing a problem before reporting it.

## License
Report and prompts: MIT License. The certificate and third-party
names and logos are not covered.
