---
description: Update hy3 to make use of the current version of hyprland
---

# Synopsis

Hy3 frequently doesn't work out of the box with the lastest version of hyprland. The goal here is a routine task to assess how to fix the current version.

In order make a seamless experience when updating - the following process should be followed:

# Steps

1. archive the existing branch: `git branch archive-12-19-26`
2. reset the `master` branch to the last commit not created by the existing user ( check user's name: `git config user.name` )
3. Attempt to build the extension: `cmake -DCMAKE_BUILD_TYPE=Release -B build; cmake --build build`
4. If the build has errors, trace it back - a lot of the time it is related to the hyprland library under `/usr/include`
5. Attempt to re-build the project!
6. If the fix builds, commit to master

`master` is directly committed to since, this is a local repository - it will be installed directly, and thus needs to point directly to the most recent rendition