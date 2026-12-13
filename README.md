# THIS IS AMIR'S WEBSITE

`public/index.html` contains the original page, its original CSS, the login/sign-up gate, and the browser code that submits appointment information. The original cream background image and Amir portrait are included at their original paths in `public/amg/`.

The server is separate because a browser page cannot securely save accounts and appointment submissions by itself.

## Run locally

Use Node.js 18 or newer. From this folder, run:

```bash
node server.js
```

Open `http://localhost:3000`, create an account, then sign in. The original website opens after a successful login. The page accepts a username or email address for login.

## Clinic admin

Set an admin email and a unique password of at least 12 characters before starting the server:

```bash
ADMIN_EMAIL=clinic@example.com ADMIN_PASSWORD='replace-with-a-long-unique-password' node server.js
```

Sign in with the admin email and password to see incoming appointment requests and update their status. The admin password is applied whenever the server starts. Keep credentials out of source files and public repositories.

Appointment submissions are saved in `data/store.json`; passwords are stored as salted hashes. The server does not send email or text notifications. For public hosting, use `NODE_ENV=production` behind HTTPS and keep `data/` on private persistent storage.
