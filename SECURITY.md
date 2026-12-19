<!-- SPDX-License-Identifier: GPL-3.0-or-later
     Copyright (C) 2026 SGC Labs contributors -->

# Security

SGC Labs makes small Windows apps that run on people's own PCs, and some of them ask Windows for administrator permission to set things up. A mistake in them matters, so tell us about one.

This page is the default for every SGC Labs repository that has no security page of its own. Where a repository has its own, that one applies.

## How to report a problem

Use GitHub's private reporting: open the **Security** tab of the repository and choose **Report a vulnerability**. Only the maintainers can read it. Do not open a public issue for a security problem.

If a repository has no **Report a vulnerability** button, report it in the [shared library's repository](https://github.com/sgc-labs/sgc-shared/security/advisories/new) and say which repository it is about.

A good report says which app and version, what you did, what you expected and what happened instead. You do not need to write an exploit. Leave out anything personal.

## What to expect

- We read every report. We aim to answer within a week, and say so if it will take longer.
- If it is a real problem we fix it, tell you when the fix is out, and credit you if you want that.
- We ask you to keep the details private until a fixed version is out.

## What is supported

- **Apps:** until an app reaches version 1.0, only its newest release is supported. Older ones are not patched; update instead. An app with no release yet: its newest code.
- **The shared library:** the newest commit on its main branch. The apps fix a problem by taking it.

## What is in scope

Anything in the repository you are reporting on. Problems in Tor itself or in Windows belong with those projects; tell us too if our use of them makes it worse.
