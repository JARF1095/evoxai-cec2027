# EvoXAI 2027 — Explainable Evolutionary Intelligence

**Evolutionary Computation for XAI and XAI for Evolutionary Search**

Proposed special session at the 2027 IEEE Congress on Evolutionary Computation (IEEE CEC 2027), Edinburgh, 25–28 July 2027.

## About

EvoXAI brings together research on evolutionary computation for explainable AI and explainable AI for evolutionary search. The website contains the full session description, 12 research topics, submission instructions, conference calendar and organizing committee.

The session is identified as a proposal until its acceptance is confirmed. Dates and links are retained from the supplied website; check the [official conference website](https://ieeecec.org/2027/) and EDAS before public release.

## Organizers

| Name | Affiliation | Email |
| --- | --- | --- |
| Diego Oliva | Universidad de Guadalajara, Mexico | diego.oliva@cucei.udg.mx |
| Jorge Ramos-Frutos | Tecnológico Nacional de México Jiquilpan, Mexico | jorgearmando.rf@jiquilpan.tecnm.mx |
| Oscar Ramos-Soto | Universidad de Guadalajara, Mexico | oscar.ramos9279@alumnos.udg.mx |

## Repository structure

```text
evoxai-cec2027/
├── index.html
├── styles.css
├── README.md
├── .nojekyll
└── Organizers/
    ├── Diego Oliva.jpeg
    ├── Jorge Ramos_Frutos.jpeg
    └── Oscar Ramos Soto.jpeg
```

Photographs are not included in this package. Copy the original photographs into `Organizers/`, using exactly the filenames above (including spaces, underscores, case and extensions). Until they are added, initials appear automatically. The site uses HTML and CSS without external frameworks; a small inline error handler enables the photo fallback.

## Local preview

1. Extract the ZIP archive.
2. Keep `index.html` and `styles.css` in the same directory.
3. Add the organizer photographs as described above.
4. Open `index.html` in your browser. No installation is required.

Optionally run `python -m http.server 8000` in the project folder and visit `http://localhost:8000/`.

## Deploy to GitHub Pages

### Option A — Upload through the browser

1. Sign in to GitHub and open https://github.com/new.
2. Create a public repository named `evoxai-cec2027`. Do not initialize it with another README if you plan to upload this project.
3. Open the repository and select **Add file → Upload files** (or the upload link in an empty repository).
4. Upload the contents of the extracted folder, not the ZIP. Ensure `index.html` and `styles.css` are at the repository root, and `Organizers/` retains its folder structure. Include `.nojekyll` if available.
5. Commit the changes to `main`.
6. Open **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
7. Check the **Actions** tab for a successful deployment and return to **Settings → Pages** for the published URL.

### Option B — Git Bash (new empty repository)

Open Git Bash in the extracted project folder. After creating an empty public repository, run:

```bash
git init
git add .
git commit -m "Publish EvoXAI website"
git branch -M main
git remote add origin https://github.com/JARF1095/evoxai-cec2027.git
git push -u origin main
```

Replace the account or repository name if different. Then enable Pages as in steps 6–7 above.

### Existing repository

If the repository already exists, use its local clone (or clone it first), copy the new files into it, preserving the `Organizers/` directory, and run:

```bash
git status
git add index.html styles.css README.md .nojekyll Organizers/
git commit -m "Redesign EvoXAI website"
git push origin main
```

If the remote is wrong, inspect `git remote -v` and correct it with `git remote set-url origin https://github.com/JARF1095/evoxai-cec2027.git`.

Expected URL (once deployed, assuming the above account and repository):

https://jarf1095.github.io/evoxai-cec2027/

## Maintenance

- Edit `index.html` to update text, dates, links or organizers.
- Edit the design tokens at the top of `styles.css` to update the color palette.
- Keep repeated deadline text in the event summary, submission card and calendar synchronized.
- Confirm session acceptance and its EDAS listing before changing the proposal status in the hero and footer.
- Verify photographs, navigation and external links after deployment.
