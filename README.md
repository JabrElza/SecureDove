# SecureDove

A chat app where the server can't read your messages.

Messages get encrypted in your browser before they're sent. The server only stores scrambled text, so even someone with full access to the database can't see what you wrote.

## What it does

- Private one-on-one chat with end-to-end encryption
- Login with optional 2FA (two-factor authentication)
- Key fingerprints, so you can check you're really talking to the right person
- Warnings when a message was changed, faked, or sent twice
- Login limits, so nobody can sit there guessing passwords

## How the encryption works

1. Your browser makes its own key pair. The private key stays in your browser and can't be exported.
2. The server only holds public keys.
3. When you open a chat, both browsers work out the same secret key on their own (ECDH P-256 and HKDF-SHA256). That key never gets sent anywhere.
4. Each message is locked with AES-256-GCM and a new random IV. If anyone changes even one bit, it won't open.
5. Every message is tied to its conversation, so it can't be copied into a different chat.

## Run it

You need [Docker](https://www.docker.com/) and `openssl`. On Windows, run these inside WSL.

```bash
./setup.sh                     # makes your local keys and certificate, only needed once
docker compose up -d --build
```

Open **https://localhost**. Your browser will warn you about the certificate because it's self-signed. That's expected on your own machine, so click past it.

To stop it:

```bash
docker compose down
```

## Try it

1. Open a normal window and an incognito window.
2. Make a different account in each one.
3. In each window, click **Chat** and copy **Your ID** from the top.
4. Paste the other account's ID and click **Open Chat**.
5. Send a few messages.

Now look at what the server actually has:

```bash
docker compose exec mongo mongo securedove --quiet --eval 'db.messages.find({}, {_id:0, ciphertext:1, iv:1}).forEach(printjson)'
```

You'll only see scrambled text.

## We broke it, then fixed it

Another team attacked our app and wrote up what they found. This is what we fixed:

| Problem | Fix |
|---|---|
| File paths could reach outside the public folder | The server only serves files inside `public/` |
| You could change a password without entering the old one | It now asks for your current password or a 2FA code |
| The 2FA secret was sent to an outside QR code site | The QR code is made in your browser |
| Account changes went by username, which can change | They now go by an account ID that never changes |
| Two people signing up at once could get the same username | The database blocks duplicates |

## My part

This was a team of six. I worked on:

- The encryption module and its tests (`public/js/crypto-service.js`)
- The fingerprint check between two users (`public/js/contact-verifier.js`)
- Asking for the current password before changing it
- Requiring login for user search and limiting the results
- Tests that make sure the fixed bugs don't come back

## Run the tests

```bash
node tests/crypto/run-node.mjs
node tests/verify/run-node.mjs
node tests/keys/run-node.mjs
node tests/qr/run-node.mjs
python3 tests/traversal/test_traversal.py
python3 tests/totp_identity/test_totp_identity.py

pip install bcrypt
python3 tests/password_stepup/test_password_stepup.py
python3 tests/username_unique/test_username_unique.py
```

## What it doesn't do yet

- **No forward secrecy.** Each pair of users shares one long-term key, so if a private key ever got stolen, old messages could be read too. Signal fixes this by changing keys all the time.
- **One browser only.** Your key lives in one browser, so you can't read old messages on another device.
- **You have to compare fingerprints yourself.** If you skip it, a dishonest server could hand you the wrong key.

The basic page layout came from a starter template we were given.

## Built with

JavaScript (Web Crypto API), Python, MongoDB, WebSockets, nginx, Docker
