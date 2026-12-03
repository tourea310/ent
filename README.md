# ENT Clinic Tools

One page for documenting an ENT clinic visit: HPI, physical exam, procedure notes, assessment & plan (with patient instructions), and billing. Each section builds plain text to paste into Epic, and the sections feed each other (HPI → exam, HPI/exam/procedures → A&P, procedures and diagnoses → billing).

**Open it:** https://tourea310.github.io/ent/

**Privacy:** the page runs entirely in your browser. Patient information you type is never saved or sent anywhere, and reloading or closing the tab clears it. "New Patient" clears every section. The only things the page sends are Discussion Library edits (template text), and only when you click Save to GitHub.

**Discussion Library:** `discussions.md` holds the standard discussion and risks/benefits/alternatives paragraphs used in the Assessment & Plan. Edit them in the app (Assessment & Plan → Discussion Library → Save to GitHub), or edit the file here on GitHub. The page loads the latest version each time it opens, so your edits follow you to every computer. Saving from the app needs a fine-grained access token for this repository (Contents: read and write), pasted once per computer and kept only in that browser. This repository is public, so keep patient details out of the library.

`index.html` is the whole tool: one self-contained file. Updating it here updates the page within a minute or two.
