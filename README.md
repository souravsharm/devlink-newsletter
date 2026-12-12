# DevLink newsletter service

A React marketplace landing page with an email signup form. The client collects the address and a separate Express service handles email delivery through Mailgun.

## Components

- [Landing page](src/App.js) combines the navigation, featured lists, subscription form and footer.
- [Newsletter component](src/components/Subscription/NewsLetter.jsx) handles the signup interaction.
- [Express service](server/server.js) receives `POST /subscribe` on port 5000.

## Local setup

Install dependencies in both the root and [server](server/) directories. Provide `MAILGUN_API_KEY` and `MAILGUN_DOMAIN` to the server. Run `node server.js` from the server directory and `npm start` from the root. Check the client’s endpoint and use a sandbox email address for delivery tests.
