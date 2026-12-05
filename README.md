<div align="center">

# To-Do App

**A lightweight personal task list for the browser**

![To-Do App product cover](assets/readme/cover.svg)

[Live demo](https://somkid-s5.github.io/TO-DO-APP/)

![HTML](https://img.shields.io/badge/HTML-5-e34f26?logo=html5)
![CSS](https://img.shields.io/badge/CSS-Styles-1572b6?logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-f7df1e?logo=javascript)

</div>

## Overview

A small frontend learning project for creating, completing and removing personal tasks. All state is stored in the current browser; there is no backend, login or cross-device synchronization.

## Features

- Add tasks via button click or `Enter` key
- Mark tasks complete/incomplete and delete tasks
- Automatic persistence in browser `localStorage`, including completed status

## Product preview

[Open the interactive task list](https://somkid-s5.github.io/TO-DO-APP/). The cover and gallery use a live browser capture with synthetic tasks, including a completed item.


<!-- readme-gallery:start -->
## Live website screenshots

Captured from the public website by the repository screenshot workflow.

### Task list

![Task list](assets/readme/screenshots/home.png)

<!-- readme-gallery:end -->

## Tech stack

HTML, CSS, vanilla JavaScript, browser localStorage.

## Local development

Open `index.html` directly in a browser or serve locally with:

```bash
python -m http.server 8080
```

Open http://localhost:8080 after starting the server.

## Project structure

- `index.html` — task interface.
- `script.js` — event handling and local persistence.
- `styles/` — styling.

## Verification and limitations

Manually check adding a task, marking it complete, reloading the page and deleting it. The existing implementation uses HTML-based input and persistence; sanitize or use text-only rendering before adapting it to untrusted shared data. No automated test suite is included.
