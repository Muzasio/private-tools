# warden

**See and manage Linux users, groups and permissions safely.**

![warden users list](images/warden-users.png)

## What is warden?

Managing Linux accounts means many commands and files, and one typo can lock you out. warden puts them in one window that never runs as root.

**Made with:** Rust, egui

## Features

- Users, groups, sudo rules, logins and password rules in one place
- Answers "can this user write here?" and says why
- Shows the exact command before each change
- Makes a backup before each change, and can restore it
- Audit for risky accounts and setuid files

## How to use it

1. Open warden as your normal user.
2. Pick a user, group or folder.
3. Choose a change and read the command it shows.
4. Confirm with your password. Undo it in **History & restore**.

---

[← All tools](../README.md)
