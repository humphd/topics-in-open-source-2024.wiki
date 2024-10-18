# Lab 4

## Due Date

Friday Oct 4th by Midnight.

## Overview

This week we are going to practice using git remotes and merges to collaborate with our peers on some code changes.

To accomplish this we'll once again add a new feature to our 0.1 Release app repos. This lab will help you practice the following:

- creating branches to work on new features and fix bugs
- working on a more complex code change in another project you didn't write
- working with and parsing TOML files
- using `git remote` and sharing commits, branches
- using tracking branches
- understanding the difference between `git push`, `git pull`, and `git fetch`
- working with Draft Pull Requests on GitHub
- reviewing and testing a branch from another repo locally
- using `git merge`
- using `git push` to update a remote repo
- manually closing pull requests by merging/pushing

**NOTE:** it is *highly* recommended that you watch this week's video on git remotes before you start this lab. We're going to use a number of features of git that are important to understand going forward, so please ask questions if you get stuck.

## New Feature: Support using a TOML "dotfile" config file in the user's homedir

### Description

Users want to be able to specify all of their options to your tool in a [TOML](https://toml.io/en/) formatted configuration file that they store in their home directory, instead of having to pass them all as command line arguments every time.  For example, consider the following config file, `~/.your-toolname-config.toml`:

```toml
model = "gpt-4o"
api_key = "sk-...."
# etc...
```

Then, when the user runs your tool, it will search for a config file in the home dir and use those values.  Or, if the user specifies values via args, those will override the default ones in the config.

NOTE: there are [many open source TOML implementations](https://github.com/toml-lang/toml/wiki#implementations) you can use to parse the config file.  Don't write the parser yourself, pick a well maintained library instead.

### Requirements

1. The tool should look in the home dir for a "dotfile" TOML config (i.e., a file that starts with `.` and contains default options in TOML format)
1. If the file is missing, ignore this
1. If the file is present but can't be parsed as TOML, exit with an appropriate error message.
1. If the file exists and no command line args override any values, the values in the config file should be used (e.g., use the model in the config)
1. The program should ignore any options in the config file it doesn't recognize.

## Step 1. Pick a Repo to Work in and File an Issue

You are asked to add this new config file feature to another student's repo.  Pick a **new repo** from the [0.1 Submissions list](https://github.com/humphd/topics-in-open-source-2024/wiki/release-0.1#submission), ideally one that you have **NOT** worked on before. You may **NOT** add it to your own repo. Only one student can add the feature per repo.  You don't need to work as partners on each other's repos, but you can if you like.

Before you begin, check to see if an Issue is already filed for this feature.  If it is, move on to another repo. If not, file a new Issue, letting the owner know what you intend to do, and start talking to them about how you should do it via Slack or in comments in the Issue on GitHub.

NOTE: if you notice two people filing the same issue in your repo, make sure you close the second one as a duplicate of the first.

## Step 2. Create and Work on a Topic Branch

Fork and clone your partner's repo to begin your work.

Create a new topic branch for this work.  If you filed Issue 6, consider naming your branch `issue-6`.  You could also name it `config-file`, the naming is up to you.

Do all of your work on this branch, committing every significant change as you go.

You should also `git push` your branch to your fork on a regular basis.  To do so (substitute your branch name for issue-6):

```sh
$ git push origin issue-6
``` 

The `origin` remote is the repo from which you cloned, and is automatically created when you clone a repo.

You can find your work on GitHub using the appropriate URL for your branch, for example:

https://github.com/{your-username}/{your-fork-repo-name}/tree/{your-branch-name}

## Step 3. Collaborate with the Repo Owner

Create a [Draft Pull Request](https://github.blog/2019-02-14-introducing-draft-pull-requests/) at the start of the week and continually add more commits to it as you do your work over the week.  A Draft PR is a work-in-progress, and you can keep updating it until it's ready for review, at which point you can [change its status to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review).

Throughout the week, as you work on the config file feature, keep in regular contact with the owner of the repo. Don't wait until things are finished to get in touch. You are likely going to run into problems, have questions, or need advice on how they want something handled.  Work in the open and force yourself to communicate and help one another.

## Step 4. Complete the Feature

When you have completed the feature, `commit` and `push` all the changes on your branch to your fork:

```sh
$ git checkout issue-6
$ git push origin issue-6
```

Let the other student know that you're done in the GitHub Issue. [Mark your Draft PR to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review), and ask the owner of the repo to review and test your code.

## Step 5. Reviewing and Testing via Remotes

When you are reviewing and testing a PR, you often need to both read the code and also test the functionality locally.  We know how to clone a repo, but how do we work with a different repo that we didn't clone? The answer is to add a git remote.

If your repo is being worked on by another student, get the **name of their fork** and **the name of the branch** they are working on.  Next, add them as a remote to your local repo:

```sh
$ git remote add <name-of-student> <https://git-url-of-other-studnet-fork.git>
```

The `https://...git` URL is the same one you'd use to clone this repo (i.e., it is **NOT** the web URL you use in a browser, notice the `.git` extension). You can name the remote anything you like.  Just remember what you called it.  You can use `git remote` to list your remotes later, if you forget.

Next, `git fetch` their work into your local repo:

```sh
$ git fetch <name-of-student>
```

Using `git fetch` will download all the commits and branches in the remote repo to your local repo, but **NOT** merge anything (i.e., it's safe to do on any current branch).  Everything they have in their repo is now copied to your git repo.

Next set up a [tracking branch](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) in your local repo, so you can track the work on their branch (substitute the name of the student and branch):

```sh
$ git checkout -b <branch-name> <name-of-student>/<branch-name>
```

This will create a branch in your repo that points to the same commit as the other student's repo and branch.

Use this branch to review and test their work.  If you notice any issues, or something doesn't work, make comments in the pull request.  Ask the author to fix their work.

NOTE: if you ever need to update your local tracking branch to see new changes that the other student has pushed to their fork, you can do that with `git pull` (assuming tracking branch is called `issue-6`):

```sh
$ git checkout issue-6
$ git pull <name-of-student> issue-6
```

If you have any trouble working with git during this process, make sure you ask for help in Slack.  It is important that you understand how these commands work, so don't skip anything, and don't give up if you're confused!

## Step 6. Merge the Feature When Ready

For the owner of the original repo: once you are satisfied that the feature is complete, and the pull request is done, try merging it manually and pushing to your repo:

```sh
$ git fetch <name-of-student>
$ git checkout main
$ git merge <student-name>/issue-6
$ git push origin main
```

Merging the work and pushing to the main branch should automatically close the pull request.

## Step 7. Write a Blog Post

Write a blog post about the process of working on this new feature using remotes.  First, how did the code itself go?  Did you run into any problems?  How did you tackle the work?  Second, how did it go using git?  Did you find any of it difficult?  How did you get around this?  What would you do differently next time?  What did you learn from the experience?

## Submission

When you have completed all the requirements above, please add your details to the table below.
| Name          | Blog Post (URL)         | Issue URL     | PR URL | Merge Commit URL on upstream default branch |
|---------------|-------------------------|---------------|--------|-----------------------|
|Abdullah Al Mamun Fahim   | https://dev.to/aamfahim/another-week-another-feature-2e6k | [13](https://github.com/Add00/DocBot/issues/13)| [14](https://github.com/Add00/DocBot/pull/14) | [49deaf30](https://github.com/aamfahim/explainer.js/commit/49deaf305eae5744fbfdfb6788967c595d0b22e7)  |
| Peter Wan | https://dev.to/peterdanwan/toml-for-lazy-developers-3be9 | [19](https://github.com/vinhyan/barrierless/issues/19) | [20](https://github.com/vinhyan/barrierless/pull/20) | [764bf99](https://github.com/vinhyan/barrierless/commit/764bf99c18c1507604baa130dd6a080f2ef2f5c8) |
| Bregwin Jogi | https://dev.to/bregwin/learning-more-about-git-merges-and-remotes-2ld4 | [17](https://github.com/cleobnvntra/genereadme/issues/17) | [18](https://github.com/cleobnvntra/genereadme/pull/18) | [7133bc1](https://github.com/cleobnvntra/genereadme/commit/7133bc19ec1e7a896b3e4e1abeaa7d47d6f62b85) |
| Majd Al Mnayer | https://dev.to/majd_almnayer_2101/contributing-a-larger-feature-to-an-open-source-project-oo8 | [28](https://github.com/aamfahim/explainer.js/issues/28) | [29](https://github.com/aamfahim/explainer.js/pull/29) | [49deaf3](https://github.com/aamfahim/explainer.js/commit/49deaf305eae5744fbfdfb6788967c595d0b22e7) |
| Vinh Nhan | https://dev.to/vinhyan/collab-with-git-remotes-adding-toml-config-support-feature-jod | [8](https://github.com/brokoli777/RefactorCode/issues/8) | [9](https://github.com/brokoli777/RefactorCode/pull/9) | [8ce26](https://github.com/brokoli777/RefactorCode/commit/8ce26f0a9ad802da6e85fd447f414654951a6092) |
| Anh Chien Vu | https://dev.to/anhchienvu/first-time-working-with-git-remote-5dbl | [17](https://github.com/mayank-Pareek/dev-mate-cli/issues/17) | [18](https://github.com/mayank-Pareek/dev-mate-cli/pull/18) | [54ce75b](https://github.com/mayank-Pareek/dev-mate-cli/commit/54ce75ba79bacd4c746c5cae07a706a8f7cf416a) |
| Henrique Sagara | https://dev.to/htsagara/my-experience-with-virtual-environments-docker-and-shell-scripts-3k9i | [12](https://github.com/gitdevjin/code-mage/issues/12) | [13](https://github.com/gitdevjin/code-mage/pull/13) | [e5d7a33](https://github.com/gitdevjin/code-mage/commit/e5d7a33bfd014a35013057d5463aa887095a3341) |
| Nonthachai plodthong | [New Feature .toml for gimme-readme](https://dev.to/fadingna/new-feature-pr-2ep0) | [IS-33](https://github.com/peterdanwan/gimme_readme/issues/33) | [PR-34](https://github.com/peterdanwan/gimme_readme/pull/34) | [5a3982](https://github.com/peterdanwan/gimme_readme/pull/34/commits/5a3982164b34024b95fd901b35091faddd721b70) |
| Fahad Ali Khan | [github-echo](https://dev.to/fahadalikhanca/implementing-toml-configuration-support-in-github-echo-560a) | [46](https://github.com/AryanK1511/github-echo/issues/46) | [PR](https://github.com/AryanK1511/github-echo/pull/47) | [4064ccd](https://github.com/AryanK1511/github-echo/pull/47/commits/4064ccd72554a2af1b129e1020d6676457da8762)
| Huynjin Shin | https://dev.to/jinger-ale/osd600-lab-04-4fl1 | [issue9](https://github.com/HTSagara/readme_genie/issues/9)|[17](https://github.com/HTSagara/readme_genie/pull/17) | [e5d7a33](https://github.com/gitdevjin/code-mage/commit/e5d7a33bfd014a35013057d5463aa887095a3341)|
| Cleo Buenaventura | https://dev.to/cleobnvntra/working-with-git-remote-and-toml-files-4o9m | [16](https://github.com/Mounayer/OptimizeIt/issues/16) | [17](https://github.com/Mounayer/OptimizeIt/pull/17) | [34c8093](https://github.com/Mounayer/OptimizeIt/commit/34c80937e3a8fba62b0b5959939c0f1a785a1309) |
| Aryan Khurana | https://aryank1511.hashnode.dev/understanding-remotes-and-pr-reviews | [#21](https://github.com/hpatel292-seneca/ResumeEnhancer/issues/21) | [#22](https://github.com/hpatel292-seneca/ResumeEnhancer/pull/22) | [6461cbf](https://github.com/hpatel292-seneca/ResumeEnhancer/pull/22/commits/6461cbf71c566e1e5efac95a3ec6e97e376fcd89) |
| Harshil Patel | https://dev.to/harshil_patel/learning-git-fetch-pull-and-remotes-while-adding-a-feature-to-open-source-project-1730 | [#35](https://github.com/uday-rana/codeshift/issues/35) | [#36](https://github.com/uday-rana/codeshift/pull/36) | [983882c](https://github.com/uday-rana/codeshift/commit/983882c8cfd1d2c8021185061aac579a34aff818) |
| Mayank Kumar | https://dev.to/mayankpareek/tracking-and-testing-remote-branches-3n3f | [#18](https://github.com/AnhChienVu/VShell/issues/18) | [#19](https://github.com/AnhChienVu/VShell/pull/19) | [979da13](https://github.com/AnhChienVu/VShell/commit/979da13dab1e791ffa1ae737031a1cec7b937d88)
| Lily Huang | https://vriskaserket2.wordpress.com/2024/10/04/git-stuff/ | [#11](https://github.com/aldrin312/AutoCommentingTool/issues/11) | [#12](https://github.com/aldrin312/AutoCommentingTool/pull/12)|[6893a97](https://github.com/aldrin312/AutoCommentingTool/commit/6893a972804b178fb89f94c0309fa8a860576621)
| Uday Rana | https://dev.to/udayrana/parsing-some-toml-12n8 | [#8](https://github.com/KrinsKumar/Scrappy/issues/8) | [#9](https://github.com/KrinsKumar/Scrappy/pull/9) | TBD |
| Arina Kolodeznikova | [Using Gite Remotes for Collaboration](https://dev.to/arilloid/using-git-remotes-for-collaboration-1a2m) | [#24](https://github.com/Kannav02/DialectMorph/issues/24) | [#25](https://github.com/Kannav02/DialectMorph/pull/25) | [04e10fb](https://github.com/Kannav02/DialectMorph/commit/04e10fb73126e8248c40f35c555bb57c33e4756c) |
| Ajo George | [Blog](https://dev.to/ajogseneca/contributing-a-new-feature--3lnc)| [#8](https://github.com/InderParmar/Tailor4Job/issues/8) | [PR 10](https://github.com/InderParmar/Tailor4Job/pull/10)| [0baac50](https://github.com/InderParmar/Tailor4Job/commit/0baac5032dd81303452d14d28e6c8fb19cda78d5) |
| Rong Chen |https://dev.to/elisassa/osd-lab4-adding-toml-support-to-a-github-project-3kml| [#15](https://github.com/fadingNA/chat-completion-api/issues/15) | [PR 16](https://github.com/fadingNA/chat-completion-api/pull/16)| [8f8d858](https://github.com/fadingNA/chat-completion-api/pull/16/commits/8f8d858a89e4326e9a57c0cafa0a4faf987c57bc) |
| Kannav Sethi |https://dev.to/kannav02/a-practical-approach-to-toml-files-and-remote-branch-management-hh8| [#8](https://github.com/arilloid/addcom/issues/8) | [PR 9](https://github.com/arilloid/addcom/pull/9)|[15481f0](https://github.com/arilloid/addcom/commit/15481f0b5c0afcedbb259bc52e3612d7d80c5d9e)|
| Amir Mullagaliev | [Follow my journey](https://dev.to/amullagaliev/continuous-contribution-2nj7) | [#18](https://github.com/theoforger/mastermind/issues/18) | [PR 19](https://github.com/theoforger/mastermind/pull/19) | [8549cbe](https://github.com/theoforger/mastermind/commit/8549cbe229127304c3941676f9d1394dd036b496)|
| Andrii Sych | [Blog](https://dev.to/sych_andrii/git-remote-branches-4eie)| [#1](https://github.com/jadorotan/readMeMaker/issues/1) | [PR 2](https://github.com/jadorotan/readMeMaker/pull/2) | [8118e1](https://github.com/jadorotan/readMeMaker/commit/8118e1f42915ae8d83b96c40f38ce2d2f6b833dc) |
| Adam Davis | https://dev.to/add00_3/adding-a-toml-file-config-1ibi | [35](https://github.com/SychAndrii/infusion/issues/35) | [36](https://github.com/SychAndrii/infusion/pull/36) | [176c570](https://github.com/SychAndrii/infusion/commit/176c570a7c72e32d96ab818b9621e75859523903) |
| Aldrin Fernandez | https://dev.to/aldrin312/lab-4-remote-git-and-toml-2gmm | [8](https://github.com/mpa-LHutchinson/Auto-README/issues/8) | [9](https://github.com/mpa-LHutchinson/Auto-README/pull/9) | [77cd694](https://github.com/mpa-LHutchinson/Auto-README/commit/77cd69427f2dbcf0059d4fe32ad112f8b48afd29) |
| Liam Hutchinson | https://dev.to/mpalhutchinson/week-4-lab-4-toml-file-support-17o | [13](https://github.com/cduarte3/f2read/issues/13) | [14](https://github.com/cduarte3/f2read/pull/14) | [a25dc43](https://github.com/cduarte3/f2read/commit/a25dc438b17be1a3dd2795b22495bc17a1cbf67c) |
| Christian Duarte | https://dev.to/cduarte3/week-5-lab-4-239p | [11](https://github.com/ajogseneca/DocBot/issues/11) | [12](https://github.com/ajogseneca/DocBot/pull/12) | [9f3a5c4](https://github.com/ajogseneca/DocBot/pull/12/commits/9f3a5c48411f240ba630c9d687b452177cfdc2dd) |
| Theo | https://dev.to/theoforger/working-with-config-files-4n06 | [#9](https://github.com/mulla028/PolyglotCode/issues/9) | [#10](https://github.com/mulla028/PolyglotCode/pull/10) | [c67ff3b](https://github.com/mulla028/PolyglotCode/commit/c67ff3b0775f8f1fa082c68d0517692f4364b9a1) |
| Tasbi Tasbi | https://dev.to/tasbi03/-how-i-made-your-life-easier-with-toml-configs-in-an-open-source-project-32n1 | [10](https://github.com/MadhurSaluja/Code-Complexity-Pro/issues/10) | [11](https://github.com/MadhurSaluja/Code-Complexity-Pro/pull/11)| [f58b875](https://github.com/tasbi03/Release-0.1/commit/f58b875048de815049d66322c8fe0f54cf2d09f5)
|Madhur Saluja|https://dev.to/msaluja/blog-post-diving-into-someone-elses-code-the-tale-of-a-toml-fix-25bm | [11](https://github.com/tasbi03/ReadCraft/issues/11) |[12](https://github.com/tasbi03/ReadCraft/pull/12)| [6777001](https://github.com/tasbi03/ReadCraft/commit/67770014a27f2ccfbab14817774d435789b73634)
|Krinskumar|[My Blog](https://dev.to/krinskumar/osd-lab-4-toml-configs-pmg) | [My Issue](https://github.com/Elisassa/Code-Formatter-Advisor/issues/5) |[My PR](https://github.com/Elisassa/Code-Formatter-Advisor/pull/6)| Merge in progress
|Inderpreet Singh Parmar|[Blog](https://dev.to/inderpreet/blog-post-adding-toml-config-file-support-in-an-open-source-project-161k) | [My Issue](https://github.com/lilyhuang-github/rat-assistant/issues/20) |[My PR](https://github.com/lilyhuang-github/rat-assistant/pull/21)| Merge in progress
