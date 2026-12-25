# Security

## Reporting a problem

Use GitHub's private reporting on the affected repository: **Security** tab,
then **Report a vulnerability**. That opens a private advisory only you and I
can read.

If the form is not there, open an issue that says what is affected without the
steps to reproduce it, and I will move the conversation somewhere private.

Please do not open a public issue with a working exploit or a live credential.

## What is in scope

- A lab that does something outside its own kind cluster
- A script that writes where it says it only reads
- A workflow in `quorumops/.github` that would run unreviewed code with more
  than read access

## What happens to a report

I aim to reply within a week, fix what is mine to fix, and credit you in the
advisory unless you would rather I did not.
