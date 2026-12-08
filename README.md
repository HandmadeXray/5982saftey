# 5982 FRC Safety Training

This was made with the intent of giving other teams the starting basics for FRC.
This is also a static website that can teach students shop rules and tool use, quizzes them, and tracks mentor sign-offs. No build step, no dependencies.
 
## Host it on GitHub Pages (if you copy)
1. Create a new GitHub repo and upload `index.html` and `README.md`.
2. Go to **Settings > Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. Your site will be live at `https://<username>.github.io/<repo>/` in a minute or two.
 
## Make it Yours
Open `index.html` and edit the top of the `<script>`:
- `CONFIG.team`: your team name.
- `CONFIG.passMark`: quiz pass percentage.
- `CONFIG.requireMentor`: `false` by default (quiz only). Set to `true` to require a mentor sign-off and show the Mentor tab.
- `MODULES`: add, remove, or edit tools, rules, and quiz questions.
 
## Notes
- Progress is saved in each browser's localStorage, so it is per device.
- If mentor sign-off is turned on, it is honor-system. Keep an official paper or spreadsheet log too.
- This is a training aid. It does not replace your school's or sponsor's safety rules, hands-on instruction, or mentor supervision.
 
## Resources tab (manual, SDS sheets, links)
Edit the `RESOURCES` list in `index.html`. Upload your PDFs to a `files/` folder in the repo (SDS sheets in `files/sds/`) and make the `url` match the file name, for example `files/sds/cutting-fluid.pdf`. Web links just start with `https://`. If a local file is missing, the site shows a red note under it.
 
