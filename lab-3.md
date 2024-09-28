# Lab 3

## Due Date

Friday Sept 27 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes in a single project, and use git merges.  To do this we'll continue to add some features to our 0.1 repos. This lab will help you practice the following:

- creating multiple branches to work on new features and fix bugs
- working on multiple code changes in parallel on separate topic branches
- adding features to existing code
- using `git merge` to do `fast-forward` and `three-way-recursive` merges
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your own 0.1 repo (i.e., you can work on your own code this week).  Pick 2 of the following features to add to your project:

1. Support multiple files and/or folder arguments.  It should be possible to pass your tool multiple files and/or folder paths, and the files within should get processed.
1. Make sure that the program exits with appropriate error codes and helpful error messages (stderr) in all cases.  If there are no errors, exit with `0`.  Otherwise, exit with a non-zero exit code (e.g., `1`).
1. Add support for another provider other than the one(s) you currently use.  For example, add support for Cohere, Gemini, Grok, OpenAI, OpenRouter, etc.  Talk to your classmates who already use these providers to get tips on how to do the integration.
1. Allow using multiple models at once.  The user should be able to specify multiple models, and output files should get generated for each model, allowing for comparisons.
1. Add support for streaming responses with `--stream/-s`. When writing to `stdout` you will stream the response live as it updates vs. all at once at the end.
1. Add support for using a `.gitignore` file to exclude files/folders when processing a directory.  If the user has a `.gitignore`, parse it and use that to build filesystem glob patterns to ignore
1. Pick another feature to implement of your own choosing.  Confirm that it's OK with your professor (it probably is).

In your project's GitHub repo, file Issues for each of the two features you want to add, and discuss the changes you will make in the Issue's descriptions.  Make sure the Issues are complete and detailed.

## Step 2. Create Topic Branches

For each of your chosen features, create a new, separate topic branch.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new topic branches off of `main`:

```sh
$ git checkout main
$ git checkout -b issue-10
$ git checkout -b issue-11
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.  None of your work should happen on `main` (we'll only merge there).  All work should be done on one of the **topic branches** you just made.

NOTE: you switch between your branches using `git checkout issue-10` or `git checkout issue-11` (use your branch names).  You can only switch branches if your working directory is **clean** (i.e., you committed any changes).

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modifying the same files and/or functions.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.  The less code you change, the easier it will be to merge everything later.

You can work on the features one after the other, or in parallel, but you may not merge until both are done!  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

One of git's powers is to allow you to have many different versions of the same code all in existence at the same time.  This lets you quickly move back and forth between different projects on the same repository, without having to worry about losing your work.

Remember to `git add` and `git commit` as you go, and put all your commits on the correct branch.  Every change for Issue #10 goes on the issue-10 branch, etc.

## Step 4. Merge Your First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to **merge**.

We merge **into** a branch, so start by switching to your default branch (i.e., `main`) and merge the first feature branch (e.g., issue-10):

```sh
$ git checkout main
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `main` since you created your topic branches, git will do a `fast-forward` merge.  Confirm that it did, using `git log`.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`):

```sh
$ git checkout main
$ git merge issue-11
```

This merge will likely require a `three-way recursive` merge, since git can't `fast-forward` your `main` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.  If you need help, ask on Slack.

When you're done, the `main` branch should contain the code for both feature branches, and both features should be working. Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `main` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `main` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Main Branch to GitHub

Push your fully merged and tested `main` branch to GitHub:

```sh
$ git push origin main
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `11a9e21d73df8cbd67db7163b42b30e052fbcca0` commit (which we can shorten to `11a9e21`) for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issues URLs | Merge Commit URLs |
|---------------|-------------------------|---------------|-------------------------------|
| Majd Al Mnayer  | [OptimizeIt: Merge Conflicts & Three-Way-Recursive merges](https://dev.to/majd_almnayer_2101/optimizeit-merge-conflicts-three-way-recursive-merges-1i27) | [14](https://github.com/Mounayer/OptimizeIt/issues/14), [15](https://github.com/Mounayer/OptimizeIt/issues/15) | [679a7b1](https://github.com/Mounayer/OptimizeIt/commit/679a7b146aebda4b4512aae21a451744f8107012), [45137a2](https://github.com/Mounayer/OptimizeIt/commit/45137a2620fc096fc476598b731755c608968c4b)|
| Cleo Buenaventura | [Learning three-way recursive merge](https://dev.to/cleobnvntra/learning-three-way-recursive-merge-2kg0) | [14](https://github.com/cleobnvntra/genereadme/issues/14), [15](https://github.com/cleobnvntra/genereadme/issues/15) |[1f7222d](https://github.com/cleobnvntra/genereadme/commit/1f7222d14a60d6b0b659dcf936a4debc7060a674), [3d0b9cf](https://github.com/cleobnvntra/genereadme/commit/3d0b9cf504c103edf6fae4c43158f4641c1d38ff) |
| Nonthachai Plodthong | [Git Merge ChatMinal](https://dev.to/fadingna/git-merge-2nd2) | [10](https://github.com/fadingNA/chat-completion-api/issues/10) , [11](https://github.com/fadingNA/chat-completion-api/issues/11) | [55d0fa](https://github.com/fadingNA/chat-completion-api/commit/55d0fa8290c1a6ffc5e4a1c26bc6df15dffa3def) , [3fc5152](https://github.com/fadingNA/chat-completion-api/commit/3fc5152132f2aa4c74f6c61b0890b248bec15cee) |
| Krinskumar Vaghasia | https://dev.to/krinskumar/merging-branches-lab-03-19ne | [6](https://github.com/KrinsKumar/Scrappy/issues/6) [7](https://github.com/KrinsKumar/Scrappy/issues/7) | [947c74d](https://github.com/KrinsKumar/Scrappy/commit/947c74d89adf6b526924f7ba9a002641841a3d05) [4781f16](https://github.com/KrinsKumar/Scrappy/commit/4781f1677dd5214989b88a980dc0d11a05273fdb)
| Lily Huang | https://wordpress.com/post/vriskaserket2.wordpress.com/89 | [15](https://github.com/lilyhuang-github/rat-assistant/issues/15) [16](https://github.com/lilyhuang-github/rat-assistant/issues/16) | [b2a8f89](https://github.com/lilyhuang-github/rat-assistant/pull/17/commits/b2a8f89c40d92d2a3fc5b0fd1c9d970cf120bc75) [daacc4b](https://github.com/lilyhuang-github/rat-assistant/pull/13/commits/daacc4b8186ade892bb602d8e8ae1a0a5d61151b) |
| Rong Chen | https://dev.to/elisassa/osd-lab3-9dm | [3](https://github.com/Elisassa/Code-Formatter-Advisor/issues/3) [4](https://github.com/Elisassa/Code-Formatter-Advisor/issues/4) | [ff7fe31](https://github.com/Elisassa/Code-Formatter-Advisor/commit/ff7fe314eff1bec9c27ebab23f89da7c2db24524) [2cd0189](https://github.com/Elisassa/Code-Formatter-Advisor/commit/2cd0189fd9b57ba79936a0257cf568e540b2f89e) |
| Kannav Sethi | https://dev.to/kannav02/merge-conflicts-and-three-way-merges-3365 | [22](https://github.com/Kannav02/DialectMorph/issues/22) , [23](https://github.com/Kannav02/DialectMorph/issues/23) | [a8cd0a3](https://github.com/Kannav02/DialectMorph/commit/a8cd0a3ac1d729846b909b6c7441004850e4fb73) , [38a0918](https://github.com/Kannav02/DialectMorph/commit/38a0918262de8bf4667bbefbb02562ccb0caacc3)|
| Bregwin Jogi | https://dev.to/bregwin/dealing-with-merge-conflict-trauma-osd6005-74j | [6](https://github.com/brokoli777/RefactorCode/issues/6) , [7](https://github.com/brokoli777/RefactorCode/issues/7) | [051dad8](https://github.com/brokoli777/RefactorCode/commit/051dad821f79c6953dabe18af0967430b54ee705), [b652f5b](https://github.com/brokoli777/RefactorCode/commit/b652f5bc587f123a42e16f591ca3866c60cf1d3f)|
| Theo | [A Rusty Three-Way Merge](https://dev.to/theoforger/a-rusty-three-way-merge-56d3) | [#16](https://github.com/theoforger/mastermind/issues/16), [#17](https://github.com/theoforger/mastermind/issues/17) | [d6d8bfc](https://github.com/theoforger/mastermind/commit/d6d8bfcc2a4e0116122fff0eca83a5412f5b1496), [86a366a](https://github.com/theoforger/mastermind/commit/86a366aa56528605f895168016144ef7f2dda5d3) |
| Uday Rana | https://dev.to/udayrana/learning-how-git-merge-works-3k4k | [#27](https://github.com/uday-rana/codeshift/issues/27), [#34](https://github.com/uday-rana/codeshift/issues/34) | [8c0288e](https://github.com/uday-rana/codeshift/commit/8c0288e25cd0ea103d6a437898f539d14bf84b1e), [9dd8cab](https://github.com/uday-rana/codeshift/commit/9dd8cab7c1b6c730b569b7ab7ead1f93288cc5a1) |
| Hyunjin Shin | https://dev.to/jinger-ale/lab03-ej9 | [issue 10](https://github.com/gitdevjin/code-mage/issues/10), [issue 11](https://github.com/gitdevjin/code-mage/issues/11) | [6610de5](https://github.com/gitdevjin/code-mage/commit/6610de59986af26b77e65e364dde1cb23c09717f), [b10417a](https://github.com/gitdevjin/code-mage/commit/b10417aa266622626219ee36099e0f10d7b7c848) |
| Vinh Nhan | TBD | [Issue #16](https://github.com/vinhyan/barrierless/issues/16), [Issue #17](https://github.com/vinhyan/barrierless/issues/17) | [Issue #16, 4446d7](https://github.com/vinhyan/barrierless/commit/4446d7eae4c580843346d177147eaaa817593dc2), [Issue #17, 42532fa](https://github.com/vinhyan/barrierless/commit/42532fa7128d5b225243ec69759cc2833c9d49c8) |
| Peter Wan | <https://dev.to/peterdanwan/gitting-funky-with-git-merge-5dpm> | [Issue #11](https://github.com/peterdanwan/gimme_readme/issues/11), [Issue #30](https://github.com/peterdanwan/gimme_readme/issues/30) | [4dd7dab](https://github.com/peterdanwan/gimme_readme/commit/4dd7dabfd812fa2ca7a1cfa8ba1db54f4cb2b6ab), [45cffa9](https://github.com/peterdanwan/gimme_readme/commit/45cffa902863ad99386e274b50574260862f8a84)|
| Abdullah Al Mamun Fahim | https://dev.to/aamfahim/fast-forward-merge-vs-three-way-recursive-merge-34e1 | [#26](https://github.com/aamfahim/explainer.js/issues/26), [#27](https://github.com/aamfahim/explainer.js/issues/27) | [5dffb](https://github.com/aamfahim/explainer.js/commit/5dffb8be4e019bf278c9617f5dbb9cc8ccec5571) , [29c31](https://github.com/aamfahim/explainer.js/commit/29c31bd8ab656243296f7370bf41014c40ca75fe) |
| Anh Chien Vu | https://dev.to/anhchienvu/working-with-merge-in-git-752 | [#15](https://github.com/AnhChienVu/VShell/issues/15), [#16](https://github.com/AnhChienVu/VShell/issues/16) | [90d75a4](https://github.com/AnhChienVu/VShell/commit/90d75a49b814e2d91fbd170137234b941ba3c17d) , [dd671de](https://github.com/AnhChienVu/VShell/commit/dd671de24612571dfc18d336ca9c48e09325a1c0) |
| Harshil Patel | https://dev.to/harshil_patel/working-simultaneously-on-different-branches-and-merging-them-2mbf | [#19](https://github.com/hpatel292-seneca/ResumeEnhancer/issues/19), [#18](https://github.com/hpatel292-seneca/ResumeEnhancer/issues/18) | [80368e8](https://github.com/hpatel292-seneca/ResumeEnhancer/commit/80368e828861d293db588ebde0ca51bc5944c0d5) , [56d0384](https://github.com/hpatel292-seneca/ResumeEnhancer/commit/56d038491974205b4e02e3fb8a686088770dcbf4) |
| Aldrin Fernandez | https://dev.to/aldrin312/lab-3-branch-merging-4d6f | [#9](https://github.com/aldrin312/AutoCommentingTool/issues/9), [#10](https://github.com/aldrin312/AutoCommentingTool/issues/10) | [917d57c](https://github.com/aldrin312/AutoCommentingTool/commit/917d57cc0f882eb22c06144e7d94d0b31b91f7d6), [cd982fb](https://github.com/aldrin312/AutoCommentingTool/commit/cd982fbd05ac0a5f1fe2dee26873cd93bace69e7) |
| Henrique Sagara | https://dev.to/htsagara/handling-merge-conflicts-in-git-how-to-fix-and-prevent-them-1m62 | [#6](https://github.com/HTSagara/readme_genie/issues/6), [#8](https://github.com/HTSagara/readme_genie/issues/8) | [229defe](https://github.com/HTSagara/readme_genie/commit/229defe75682873f71453ec281f4a6cb8d45b099), [43967e](https://github.com/HTSagara/readme_genie/commit/43967e10cf75de8f0a924695d59317ce05feb41f) |
| Liam Hutchinson | https://dev.to/mpalhutchinson/week-4-lab-4-merge-branches-4bop | [#6](https://github.com/mpa-LHutchinson/Auto-README/issues/6), [#7](https://github.com/mpa-LHutchinson/Auto-README/issues/7) | [504c3ab](https://github.com/mpa-LHutchinson/Auto-README/commit/504c3ab647d6d90b919dd38014afdf767109b88b), [32650c4](https://github.com/mpa-LHutchinson/Auto-README/commit/32650c45b32da1e2f1629c3eb1c0ea83eab0649a) |
| Inderpreet Singh Parmar  | [Implementing Multi-Model and Provider Support in Tailor4Job: Handling Merge Conflicts](https://dev.to/inderpreet/implementing-multi-model-and-provider-support-in-tailor4job-handling-merge-conflicts-313h) | [#6](https://github.com/InderParmar/Tailor4Job/issues/6), [#7](https://github.com/InderParmar/Tailor4Job/issues/7) | [51e20de](https://github.com/InderParmar/Tailor4Job/commit/51e20de3aef91ff6b46cb04da96e4dcf3d78785c), [f5f6e4d](https://github.com/InderParmar/Tailor4Job/commit/f5f6e4d0a791711fcd743481cbc13d3e2f2e95cc), [0629419](https://github.com/InderParmar/Tailor4Job/commit/062941963e9722c91cb42a51e25801cb1f87b151)|
| Christian Duarte  | https://dev.to/cduarte3/week-4-lab-3-54md | [#11](https://github.com/cduarte3/f2read/issues/11), [#12](https://github.com/cduarte3/f2read/issues/12) | [c9ef383](https://github.com/cduarte3/f2read/commit/c9ef383ed63bf71d8d940eba92c986c99402fb31), [9ed3394](https://github.com/cduarte3/f2read/commit/9ed339431bfa361b360bcaf87ebf101780883d42) |
| Adam Davis | [Parallel Branches in Git](https://dev.to/add00_3/parallel-branches-in-git-31gh) | [#10](https://github.com/Add00/DocBot/issues/10), [#12](https://github.com/Add00/DocBot/issues/12) | [d73f33d](https://github.com/Add00/DocBot/commit/d73f33d676a64fb3fbe975a62205131830836098), [83d85ae](https://github.com/Add00/DocBot/commit/83d85ae86d92136d86f3c5a05498af2a49042080) |
| Arina Kolodeznikova | [working-on-different-branches&merging](https://dev.to/arilloid/working-on-different-branches-merging-1dgb) | [#6](https://github.com/arilloid/addcom/issues/6) [#7](https://github.com/arilloid/addcom/issues/7) | [343fa83](https://github.com/arilloid/addcom/commit/343fa83530a794de366ecc94a627ff4362016fa8) [4bf64b2](https://github.com/arilloid/addcom/commit/4bf64b2a5cb485b14035b387169e3895cc03e656)
| Ajo George | https://dev.to/ajogseneca/docbot-new-feature-update-205k | [#7](https://github.com/ajogseneca/DocBot/issues/7),[#9](https://github.com/ajogseneca/DocBot/issues/9)| [60d3b22](https://github.com/ajogseneca/DocBot/commit/60d3b22f306aee2da470321007679a47cb726ae7),[97cdded](https://github.com/ajogseneca/DocBot/commit/97cdded2541b418d9c1c1f2584dc7471988da732)|
| Amir Mullagaliev | [MERGE TIME!](https://dev.to/amullagaliev/merge-time-3fg9) | [#7](), [#8]() | [acd8b83](https://github.com/mulla028/PolyglotCode/commit/acd8b83f7990439a21a7f023400d8cee1333c64b), [e478781](https://github.com/mulla028/PolyglotCode/commit/e478781bf4879c60a9078ca08414304775ea29d9)|
| Andrii Sych | https://dev.to/sych_andrii/fast-forward-and-three-way-merges-3kl5 | [#33](https://github.com/SychAndrii/infusion/issues/33), [34](https://github.com/SychAndrii/infusion/issues/34) | [b01f493](https://github.com/SychAndrii/infusion/commit/b01f493a8eb3c86aad00760f41f8adf0b93b231e),[c2248b](https://github.com/SychAndrii/infusion/commit/c2248b3bffec599baeff38c1ca1b582255a60f3c) |
| Tasbi Tasbi| https://dev.to/tasbi03/tackling-merges-conflicts-and-new-features-in-readcraft-7jd| [8](https://github.com/tasbi03/ReadCraft/issues/8) , [9](https://github.com/tasbi03/ReadCraft/issues/9) | [092caeb](https://github.com/tasbi03/ReadCraft/commit/092caeb1aa7ce1e9697870bc5eed18869a770a90) , [4b8f74e](https://github.com/tasbi03/ReadCraft/commit/4b8f74e8b3fff221fc39681c70052aaf672aff15)|
| Mayank Kumar | https://dev.to/mayankpareek/understanding-git-merge-4lc2 | [#15](https://github.com/mayank-Pareek/dev-mate-cli/issues/15), [#16](https://github.com/mayank-Pareek/dev-mate-cli/issues/16) | [3abdc21](https://github.com/mayank-Pareek/dev-mate-cli/commit/3abdc216e53975bd539290e048eed0c501323aa6), [7b0cd68](https://github.com/mayank-Pareek/dev-mate-cli/commit/7b0cd68b64bc74d184838ab19ae6a0a7779282c2) |
| Madhur Saluja|https://dev.to/msaluja/code-complexity-pro-conquering-multi-file-support-and-error-chaos-78f|[7](https://github.com/MadhurSaluja/Code-Complexity-Pro/issues/7), [8](https://github.com/MadhurSaluja/Code-Complexity-Pro/issues/8) |[d309865](https://github.com/MadhurSaluja/Code-Complexity-Pro/commit/d3098655f97c4185e4dbdac2fb37b3c99583573a),[37e20e8](https://github.com/MadhurSaluja/Code-Complexity-Pro/commit/37e20e872580011716c5ff3d15b0da7278d3e7e8)
| Fahad Ali Khan | [Working in Parallel Branches](https://dev.to/fahadalikhanca/working-in-parallel-branches-in-my-project-a-step-by-step-journey-36li) | Issue: [#7](https://github.com/Fahad-Ali-Khan-ca/DPS909_Release_0.1/issues/7), [#9](https://github.com/Fahad-Ali-Khan-ca/DPS909_Release_0.1/issues/9) | [ff60d](https://github.com/Fahad-Ali-Khan-ca/DPS909_Release_0.1/commit/ff60d81d6a07d85a1e20cba2c617772272195aac) [88d40f](https://github.com/Fahad-Ali-Khan-ca/DPS909_Release_0.1/commit/88d40f5c893cc5158a35b56526a651711ebe4a5d)|
|Aryan Khurana|<https://aryank1511.hashnode.dev/my-open-source-journey-week-03>|[#44](https://github.com/AryanK1511/github-echo/issues/44), [#45](https://github.com/AryanK1511/github-echo/issues/45)|[7f7889](https://github.com/AryanK1511/github-echo/commit/7f7889664b8537ad2f5dfbde615eeb08adc1e201), [32abf5](https://github.com/AryanK1511/github-echo/commit/32abf567976f870793ffc17de35749f9948e7b64)|