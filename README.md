# Ankan Verma: Portfolio

A responsive single-page portfolio built with plain HTML, CSS and JavaScript. No build step or packages.

## Files
- `index.html`: the full site (styles, scripts and embedded photo)
- `Ankan_Verma_Resume.pdf`: file served by the "Download resume" button
- `README.md`: this guide

## Features
Animated network background, typing effect, counters, project popups, skills filter,
journey timeline, terminal, light/dark mode, mobile menu, copy email, contact form.

## Run locally
Keep the files in one folder and open `index.html` in a browser.
The contact form needs the live (hosted) site.

## Deploy on Vercel
1. Open https://vercel.com/drop and log in.
2. Drop the project folder or zip, name the project and click Deploy.

## Contact form
Uses FormSubmit and sends to ankanverma725@gmail.com.
After going live, send one test message and click the activation link in the email.

## Editing
- Text: search for it in `index.html` and change it.
- Email: replace every `ankanverma725@gmail.com`.
- Resume: replace the PDF, keeping the same file name.
- Colours: edit `--bg`, `--card`, `--a` under `:root`. Light mode is under `:root[data-l]`.
- Photo: replace the long `data:image/jpeg;base64,...` value in the `<img>` tag with a file name such as `photo.jpg`, and add that file to the folder.
- Terminal commands: the `cmds` object. Popup steps: the `flows` array.
