# Lab 6

## Due Date

Friday November 1 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of **Static Analysis** tooling.  Static analysis tools operate on our source code (static) vs. running program (dynamic).  They help us maintain the quality of our source code by fixing formatting issues, spotting suspicious coding constructs, or alerting us to common errors.  Most of us wouldn't write a document in a word processor without spellcheck, and neither should programmers write code without linters and other static analysis tools.  Using these tools is critical in a collaborative project with lots of contributors.  Programming is hard, and the best programmers know that they can't do it without good tools to help them.

NOTE: I assume that some of you will already be familiar with, or using some of these tools.  In that case, I want you to try new tools you haven't used before instead (recommendations below).

**NOTE: Please watch [this week's video lecture](https://www.youtube.com/watch?v=KXdm4eQdc5s) before you start this lab.**

This lab will help you learn to work with and set up the following:

- an automatic source code formatter
- a source code linter
- command-line or project build scripts to run your static analysis tooling
- editor/IDE integration of your static analysis tooling
- write contributor documentation to setup and use your tools

For this lab you will are asked to work on your own TIL project repo.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Create a Branch

Create a branch for your work.  All steps in this lab should be done on this branch, and you are encouraged to commit regularly (e.g., after you get each step working, commit).  When you are done, you'll be asked to squash all of your commits and merge to your default branch.

## Step 2: Create a CONTRIBUTING.md File

Create a new file, `CONTRIBUTING.md`, in the root of your project.  Move all sections of your `README.md` file that deal with setup and development to `CONTRIBUTING.md`.  When you are done the `README.md` file should discuss **what** your project is and how to **use* it, and `CONTRIBUTING.md` should discuss how to **develop** it.  There are various templates and [generators](https://generator.contributing.md/) for creating your own `CONTRIBUTING.md` if you need help.

We will be adding more details to `CONTRIBUTING.md` in the next steps.

Commit all the changes you've made to git.

## Step 3: Add a Source Code Formatter

Automatic source code formatters (also known as beautifiers or "pretty printers") take source code as input and produce properly formatted output.  Their goal is to establish a common format for all source code in the project.  

Pick a source code formatter for your language and add it to your repo.  Here are some suggestions, but you are free to use another that you want to try:

- JavaScript [Prettier](https://prettier.io/) or [Oxc](https://oxc.rs/)
- Java [Google Java Format](https://github.com/google/google-java-format) 
- Python [Black](https://pypi.org/project/black/) or [Ruff Formatter](https://docs.astral.sh/ruff/formatter/)
- C# [CodeFormatter](https://github.com/dotnet/codeformatter) or [Reshaper](https://www.jetbrains.com/resharper/) or [dotnet-format](https://github.com/dotnet/format)
- Go [gofmt](https://golang.org/cmd/gofmt/)
- Rust [rustfmt](https://rust-lang.github.io/rustfmt)
- C++ [clang-format](https://www.clangpowertools.com/blog/getting-started-with-clang-format-style-options.html)

After you've picked a formatter, do all of the following: 

- Read the docs for your formatter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the formatter in your project.  This might mean adding files, packages, and settings.
- Often we configure settings for how the output should look (e.g., how to indent, where to put whitespace).  Choose any settings and add them to the formatter's configuration.  Ideally you shouldn't change the defaults if you can avoid it.  Automatic source code formatting means letting a tool decide instead of using personal preference, so *everyone* hates some parts of how the code looks, but generally we all agree it's better.
- Add any files or folders to be ignored.  You shouldn't format all the files in your project, only the ones you are developing.
- Create a simple "one-step" solution for running your formatter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language or package manager.  You must end up with a command you can run at the command line that calls your formatter.
- Run the formatter via the command line on your entire project's source code.  Look at everything it's changed and make sure things are OK, then commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the formatter until everything works again.
- Document how to use the formatter and its command line "script" in `CONTRIBUTING.md`.

How much did the formatter change your code?  Were there are lot of indentation and formatting issues?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 4: Add a Linter

Linters help us spot common and subtle mistakes that all programmers make, or help us avoid certain code patterns that lead to bugs.  We want to make it easy for ourselves and new developers joining our project to not introduce bugs or bad code.

Pick a linter for your language and add it to your repo.  Here are some suggestions, but you are free to use another that you find:

- JavaScript [ESLint](https://eslint.org) or [Oxc](https://oxc.rs/)
- Java [SpotBugs](https://spotbugs.github.io/) 
- Python [Flake8](https://flake8.pycqa.org/en/latest/index.html) or [PyLint](https://www.pylint.org/) or [Ruff](https://docs.astral.sh/ruff/)
- C# [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) 
- Go [golint](https://github.com/golang/lint) or [golangci-lint](https://golangci-lint.run)
- Rust [rust-clippy](https://github.com/rust-lang/rust-clippy#usage)
- C++ [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)

After you've picked a linter, do all of the following: 

- Read the docs for your linter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Set up the linter in your project.  This might mean adding files, packages, and settings.
- Often we configure various linting rules (e.g., what to check for and what to ignore).  Choose any settings and add them to the linter's configuration.
- Add any files or folders to ignore.  Not everything in our project can or should be linted.
- Create a simple "one-step" solution for running your linter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language or package manager.
- Run the linter via the command line on your entire project's source code, fix the warnings and errors it finds, and repeat the process until there are no issues.  Once this is done, commit the changes.
- Learn how to add one-off lint ignore comments to your code.  Often there are specific lines of code where, for one reason or another, we can't fix a linting error.  Instead, we need to tell our linter to ignore this line, or ignore this whole function, or ignore this whole file.  Make sure you know how to do this, and use it if necessary.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the linter until everything works again.  It's usually possible to disable linters via special comments in your source code, but it's a better idea to fix the code so it doesn't have any issues.  Rewrite any code that the linter says is problematic.
- Document how to use the linter and "script" in `CONTRIBUTING.md`.

How many errors or warnings did the linter produce for your code?  How hard was it to fix them all?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 5: Editor/IDE Integration

Running static analysis tools at build time (i.e., using our scripts) is great because we can automate it.  However, it's also nice to provide a way to integrate them into our editor or IDE so that we get the benefits while we are writing code.  An automatic source code formatter can be run whenever we save a file.  Similarly, we can have a linter running continuously and underlining errors or warnings as we type.  This lets us fix issues as soon as make them, and helps us produce better code.

We could set up our own personal editor to work the way we like, but then new contributors wouldn't have the same development environment as we do.  Instead, it's common to create configuration files and folders in our project that get read by the user's editor and and applied automatically.  For example, Visual Studio Code settings can be placed in a `.vscode/` folder.

Research how to integrate your Source Code Formatter and Linter into your editor.  I highly recommend using VSCode, but you can use which ever editor is most common to your language.  Add any necessary configuration folders, extensions, and files to run your formatter when the user save's their code.  Also, integrate the linter so that warnings and errors are automatically shown.

Both steps will likely involve adding plugins or add-ons to your editor, and this may also be something that you can include in a configuration file.

Once you have this working on your own computer, document how to get it working on a contributor's machine in `CONTRIBUTING.md`.  NOTE: prefer using automatic configuration files over manual instructions that people have to do.  The more you can automate this, the more likely it is that people will use it.

Commit all the changes you've made to git.

## Step 6: (Optional) Add a Git Pre-Commit Hook

If you're still up for a challenge, try to setup a git **pre-commit** hook to run your source code formatter on any changes that are being committed.  This will help developers not forget to run the formatter before they submit any changes or make a pull request.  The process for creating a git hook will be slightly different for each language or platform, so do some research.

## Step 7: Squash, Commit, Merge, Push

When you are done making code changes, rebase and squash your commits to a single commit.  Merge this with your `main` branch and push it to your `origin`.

Make note of the git commit URL for the work you did on this lab.

## Step 8: Write a Blog Post

When you have completed the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did the tools find in your code?  Did you have to fix a lot of issues?
- How did you get the tools to run from the command line?
- How did you integrate the tools with your editor/IDE?
- What did you learn from the process?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Git Commit URL                                                     |
|---------------|-------------------------|--------------------------------------------------------------------|
| Majd Al Mnayer   | [Clean Code: Open Source Linting & Formatting](https://dev.to/majd_almnayer_2101/clean-code-open-source-linting-formatting-1g8l) | [6769781](https://github.com/Mounayer/OptimizeIt/commit/67697818e66699e52ea49d88daf71f4cacc597df)|
| Abdullah Al Mamun Fahim| [Adding Static Analysis tools](https://dev.to/aamfahim/adding-static-analysis-tools-11pb)| [d01d5e9](https://github.com/aamfahim/explainer.js/commit/d01d5e9b803a3489335edd913c089a7c2e7508a2)|
| Nonthachai Plodthong | [Linting & Formatting](https://dev.to/fadingna/streamlining-python-development-integrating-black-and-flake8-with-vscode-and-pre-commit-hooks-57jj) | [96e1386](https://github.com/fadingNA/chat-completion-api/commit/96e1386ff88f609daf03a07eb97f2c802c7f8e34) |
|Aryan Khurana|<https://aryank1511.hashnode.dev/integrating-static-analysis-for-cleaner-code>|[825b4bc](https://github.com/AryanK1511/github-echo/commit/825b4bc1dcf1e229d90f1a415f5a1a5e22ec8c1e)|
|Henrique Sagara | [Setting Up Tools for Code Quality](https://dev.to/htsagara/setting-up-tools-for-code-quality-50fj) | [bcec7f5](https://github.com/HTSagara/readme_genie/commit/bcec7f5a13dfeeb2ad918e1857dd50bdf7822bf1) |
| Peter Wan | [Tips on Improving an Open Source Project](https://dev.to/peterdanwan/tips-on-improving-an-open-source-project-2peg) | [041c920](https://github.com/peterdanwan/gimme_readme/commit/041c920d962dba6b1edaeab84b21e928b2250524) |
| Cleo Buenaventura | [Formatting and Linting for consistency](https://dev.to/cleobnvntra/formatting-and-linting-for-consistency-1hpl) | [108e38d](https://github.com/cleobnvntra/genereadme/commit/108e38dc407bb828c64d8da50c32f32a553c9766)
| Bregwin Jogi | [How to Add Prettier and ESLint to your project](https://dev.to/bregwin/how-to-use-eslint-and-prettier-together-for-your-nodejs-project-k4g) | [de4d196](https://github.com/brokoli777/RefactorCode/commit/de4d1963e745d81b3a7b44746eb20e09cf973911)
| Anh Chien Vu | [Beyond Spellcheck: How Static Analysis Tools Enhance Collaboration in Coding](https://dev.to/anhchienvu/beyond-spellcheck-how-static-analysis-tools-enhance-collaboration-in-coding-2fa9) | [92aea9c](https://github.com/AnhChienVu/VShell/commit/92aea9c9bae58e2ad489d56cee51084eafe5e35f)
| Lily Huang | [Static Analysis](https://vriskaserket2.wordpress.com/2024/10/30/static-analysis/)| [79742fa](https://github.com/lilyhuang-github/rat-assistant/commit/79742fa69f90ba306a9c7eb979d0ba87f4665b73)
| Arina Kolodeznikova | [Adding Static Analysis Tools to Maintain the Code Quality](https://dev.to/arilloid/adding-static-analysis-tools-to-maintain-the-code-quality-2pb0) | [116fe13](https://github.com/arilloid/addcom/commit/116fe137fb91ffe8a8c4bd586aace10008ff4a70)
| Hyunjin Shin | [Lab 06 Blog Post](https://dev.to/jinger-ale/osd600-lab06-39p8)| [f755199](https://github.com/gitdevjin/code-mage/commit/f755199ccbedd687f8e46977d1f3dc8c016e0f8d)
| Harshil Patel | [Blog](https://dev.to/harshil_patel/automating-code-quality-a-guide-to-setting-up-formatters-linters-and-pre-commit-hooks-in-python-projects-331o) | [f97df5b](https://github.com/hpatel292-seneca/ResumeEnhancer/commit/f97df5b5b4f390a1ddca3e2ea399669fc5cca0df)
| Kannav Sethi | [Blog](https://dev.to/kannav02/local-dev-environment-and-static-code-analysis-1pda) | [882e8d0](https://github.com/Kannav02/DialectMorph/commit/882e8d0a5a6c958bb839df3cbbec57a567a63abf)
| Uday Rana | [Using Oxlint for My Node.js Project](https://dev.to/udayrana/using-oxlint-for-my-nodejs-project-45a) | [0ea10f7](https://github.com/uday-rana/codeshift/commit/0ea10f7b7ac9f99f439f81e9f854a2d511935866) 
| Adam Davis | [Formatting and Linting](https://dev.to/add00_3/formatting-and-linting-472b) | [54b7209](https://github.com/Add00/DocBot/commit/54b7209a71930d933dbbe8fa7e2cabdf10e1c36e) |
| Vinh Nhan | [Blog](https://dev.to/vinhyan/adding-static-analysis-tools-to-the-barrierless-project-3837) | [84a2001](https://github.com/vinhyan/barrierless/commit/84a20014c01d7470a1de37e8397211ee441aee8d) |
| Liam Hutchinson | [Blog](https://dev.to/mpalhutchinson/week-9-lab-6-static-analysis-tooling-5e6i) | [ef5d32a](https://github.com/mpa-LHutchinson/Auto-README/commit/ef5d32a81d72767ac887c0cbedeaa2d6a090718b) |
| Rong Chen | [Blog](https://dev.to/elisassa/-enhancing-code-quality-adding-formatters-and-linters-to-code-formatter-advisor-4g49) | [4316b6e](https://github.com/Elisassa/Code-Formatter-Advisor/commit/4316b6e62b5179900fd4288d9546546a0e7db657) |
| Amir Mullagaliev| [Blog](https://dev.to/amullagaliev/contribution-instructions-formate-code-and-linting-1m86) | [bf819af](https://github.com/mulla028/PolyglotCode/commit/bf819af162ca3ab7335288b12e5d0a88321622d1) |
| Aldrin Fernandez | [Adding Code Formatter and Linter Tools to my code](https://dev.to/aldrin312/adding-code-formatter-and-linter-tools-to-my-code-e9g) | [e3e213a](https://github.com/aldrin312/AutoCommentingTool/commit/e3e213aa398d8fd9821f25f2ed85cb5d068c095e) |
| Ajo George | [BLOG](https://dev.to/ajogseneca/lab-6-adding-static-analysis-tool-to-docbot-1856) | [4af80b6](https://github.com/ajogseneca/DocBot/commit/4af80b6b9cfb8b121a1478c66db17498a90beece) |
| Tasbi Tasbi | [Blog](https://dev.to/tasbi03/mastering-code-quality-in-readcraft-formatting-linting-and-automation-adventure-27da) | [993019d](https://github.com/tasbi03/ReadCraft/commit/993019dc78fe6aa16c008d20ba5baab927ffa387#diff-ef87df35455e8abccb373a278caa1c24262425cff2cb2da5fff1d34775702ec2) |
| Christian Duarte | [Blog](https://dev.to/cduarte3/lab-6-formatting-and-linting-23pb) | [460c938](https://github.com/cduarte3/f2read/commit/460c938a7f00bd3d1e1d3b5d5411a24ce5120818) |
| Mayank Kumar | [Blog](https://dev.to/mayankpareek/aligning-contributions-for-dev-mate-cli-599e) | [c82691f](https://github.com/mayank-Pareek/dev-mate-cli/commit/c82691f958a3bd2aa47ba20d7736aba3c3a10739)
| Theo | [(not) Adding A Code Linter, and Why Rust is Awesome](https://dev.to/theoforger/not-adding-a-code-linter-and-why-rust-is-awesome-2mfe) | [707b0c4](https://github.com/theoforger/mastermind/commit/707b0c46b51eaee0c356da06e4cc572228eb2c3d) |
| Krinskumar Vaghasia | [blog](https://dev.to/krinskumar/osd-lab-4-code-formatter-45gd) | [commit](https://github.com/KrinsKumar/Scrappy/commit/6aecb574eb2557415f27f0cf09dc922c0630ff43) |
| Madhur Saluja | [blog](https://dev.to/msaluja/simplifying-development-with-automation-and-consistency-lab-6-walkthrough-1do1) | [commit1](https://github.com/MadhurSaluja/Code-Complexity-Pro/commit/2baa3ee11892e33575175982ac31dc5de72b62f7) |
| Inderpreet Singh Parmar | [Blog](https://dev.to/inder4code/improving-tailor4job-with-ruff-224e) | [Commit 1](https://github.com/InderParmar/Tailor4Job/commit/8ba2fa231ca8b7b561610a0e9b8d10843e0ef0fb) ,[Commit 2](https://github.com/InderParmar/Tailor4Job/commit/eec5402413688e4d66bda0425fde724c366501b7), [Commit 3](https://github.com/InderParmar/Tailor4Job/commit/bdd324d8482b74393f04f8971a5f582d3301768d) |
| Fahad Ali Khan | [Blog](https://dev.to/fahadalikhanca/enhancing-code-quality-in-englishformatter-with-static-analysis-tools-13oi) | [commit1](https://github.com/Fahad-Ali-Khan-ca/EnglishFormatter/commit/79b8c22c6529b5818c8df991d46aefdb0920aed6) [commit2](https://github.com/Fahad-Ali-Khan-ca/EnglishFormatter/commit/be435f9ee3d0a7e6e4c8a0f1e80af94134cff66f)
