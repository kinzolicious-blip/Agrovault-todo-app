# AgroVault Todo App

A to-do list web app with user authentication. Users can sign up, log in, and manage their tasks. Signed-out visitors are sent to the login page and cannot see list data.

## Features
- Sign up with email/username and password.
- Log in and log out.
- Session persists across page refreshes.
- Clear errors for wrong credentials, duplicate accounts, and empty fields.
- Add, complete, and delete tasks.
- Mix of open and done(completed items.

## Stack and Hosting
- HTML, CSS, and JavaScript.
- Browser localStorage for accounts, session, and tasks
- Hosted on GitHub Pages.

## Live App
https://kinzolicious-blip.github.io/Agrovault-todo-app/
Demo login: demo@agrovault.ng / demo1234
The demo account is pre-loaded with a mix of open and done tasks.

## How to Run Locally
1. Clone this repository: `git clone https://github.com/kinzolicious-blip/Agrovault-todo-app.git`
2. Open the project folder
3. Open `index.html` in your browser
No build step or installation is required.

## Known Issues
- Data is stored in the browser with localStorage, so accounts and tasks do not sync across devices or browsers
- Clearing browser storage will remove saved accounts and tasks.
