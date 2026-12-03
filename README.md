# FRC Shop Safety & Tool Training

A static website that teaches students shop rules and tool use, quizzes them, and tracks mentor sign-offs. No build step, no dependencies.

## Host it on GitHub Pages
1. Create a new GitHub repo and upload `index.html` and `README.md`.
2. Go to **Settings > Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. Your site will be live at `https://<username>.github.io/<repo>/` in a minute or two.

## Customize
Open `index.html` and edit the top of the `<script>`:
- `CONFIG.team`: your team name.
- `CONFIG.passMark`: quiz pass percentage.
- `MODULES`: add, remove, or edit tools, rules, and quiz questions.

## Notes
- Progress is saved in each browser's localStorage, so it is per device.
- Mentor sign-off is honor-system. Keep an official paper or spreadsheet log too.
- This is a training aid. It does not replace your school's or sponsor's safety rules, hands-on instruction, or mentor supervision.
