---
name: connect-notiker
description: Set up the hosted Notiker connection, check which workspace is connected, or verify read and write access without opening a note. Use for Notiker setup and connection issues.
---

# Connect Notiker

Use the Notiker connection provided by this plugin. For a first connection, open the host's Connect action. The user signs in on Notiker, chooses one workspace, and decides whether to allow changes. Reading works with read-only access. Never ask the user to paste a password, token, login link or verification secret into chat.

Call `workspace` to check the current connection. Report the returned name when present, whether it uses folders or nested pages, and whether the grant allows writes. This check does not read any notes. A workspace name alone cannot identify the account. If the named workspace differs from the one requested, stop before opening notes. Have the user select the intended workspace through Connect.

If the user's Notiker app gives them a specific connection-check prompt with a one-time code, follow that prompt using `tree` with `check_code` alone. Use that code once on the intended connection. An ordinary list of titles cannot verify a code. If verification fails, follow the tool's recovery message without retrying or switching accounts.

If the host has not loaded `workspace` yet, explain that access is unverified. Refresh the connection or start a new conversation with Notiker enabled. Do not substitute a note read or a test write.

A read-only grant can still find and summarize documents. If the requested action needs a write, offer a draft in chat. To change the grant, the user can choose **Disconnect** for the matching approval in Notiker under **Settings → AI apps → Authorized apps**, remove the old connection in the host, then connect again with the desired access. Older approvals may appear under **Settings → API tokens**. If the company requires single sign-on, direct the user to [Notiker](https://notiker.com/app) to confirm access before continuing.

For setup alone, finish with a useful example in the user's language, such as “Show my five most recently edited notes.” Run that search only when requested. If the user already asked for a note task, continue that task using the Notiker skill.
