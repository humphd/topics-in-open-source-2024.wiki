# Lab 9

## Due Date

Friday November 22 by Midnight.

## Overview

This week we are doing a software release and getting our code into the hands of users.  GitHub is great for developers, but users don't want to have to clone and build your project to run it locally.  We need to provide a release that can be easily installed and run.

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software releases
- git tags
- package managers
- user testing

For this lab you are asked to work on your own project, but you're welcome to help each other as needed.

**NOTE: this lab provides fewer defined steps and requires more research on your part. This is due to the fact that different languages and platforms have different approaches and technologies (i.e., there isn't a simple answer to "how do I release my code?").  Remember that open source is fundamentally about community, and you can and should collaborate with your peers on a solution.** 

## Step 1: Choose a Package and Release Method

Modern software releases rely on package managers and centralized package repositories.  Each technology ecosystem has a slightly different way of doing it, but the concepts are the same:

1. create a reproducible, automated build
1. use some variant of [semantic versioning](https://semver.org/) to precisely identify and communicate the version
1. use `git` and tags to log releases in project history
1. add "package" file(s) of some kind, identifying dependencies and which files should be included
1. upload to a central repository for shared hosting of the release

Depending on the language and ecosystem you are using, here are some recommended approaches to creating your release:

* Node.js: [use npm](https://docs.npmjs.com/packages-and-modules/contributing-packages-to-the-registry)
* Python: [use PyPI](https://packaging.python.org/tutorials/packaging-projects/) or [poetry](https://python-poetry.org/)
* Java: [use Maven Central](http://tutorials.jenkov.com/maven/publish-to-central-maven-repository.html)
* C#: [use NuGet](https://docs.microsoft.com/en-us/nuget/create-packages/overview-and-workflow)
* Go: [use pkg.go.dev](https://pkg.go.dev/)
* C++: use one of [vcpkg](https://github.com/Microsoft/vcpkg) or [conan](https://conan.io/) or [build2](https://build2.org/)
* Rust: use [crates.io](https://doc.rust-lang.org/cargo/reference/publishing.html)

*NOTE: If you need/want to use something other than these, that's also fine.  Please speak with me to discuss your thinking. It's probably OK, but I want to help you avoid any problems.*

Once you have made your choice, begin reading the docs for your chosen package format and registry.

## Step 2: Implement Packaging Steps

Based on your research in step 1, begin to implement your release requirements.  This may mean adding more to your build system, writing scripts, creating new files, moving existing files into a new structure, adding dependencies, etc.

As you work, keep track of everything you needed to do in order to set up the necessary requirements for your release.  These steps, along with all your research and learning, should all go in your final blog post.

## Step 3: Tag your Release

Refresh your memory about how [git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) work.  While we use branches to record our position in a moving line of development, tags allow us to fix a point in the past that we can easily revisit in the future.  We want to be able to easily find the 1.0.0 version of our code, as well as the 1.0.1 version, and neither should ever change once we've made them.

Practice creating some tags.  To begin, try creating an [Annotated Tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging#_annotated_tags) for v0.9.0.  Later, when you do your actual release, you can use `v1.0.0` (or `v1.0.1`, `v1.0.2` as you experiment and fix bugs in the process).  When we release software, we never go back and update it, even if there was a bug.  Instead, we always create new tags and releases and leave the old release as-is.

When you are done creating tags on `main` you can use `git push --follow-tags` to push them to GitHub.

## Step 4: Do a Release

Once you have your release process figured out, have set up your project to support your chosen package registry, and understand how to tag, it's time to do a release.

Create a `v1.0.0` release of your project, and submit it to your chosen package registry.  If you make a mistake, don't panic!  Simply fix your mistake and do another release using a PATCH update (e.g., `v1.0.1`).

Do as many releases as you need to get this right.

## Step 5: Update Your Docs

Now that your software can be used via a package registry, you need to update your `README.md` file to give full instructions on using your code.  Re-read your `README.md` and update all the information about how to download and install your project from a user's perspective.

To do this, try setting up a new project that uses your code via the package registry.  Make sure you are able to get it working locally using your instructions.

Once you are done, commit and push these changes to your origin.

## Step 6: User Testing

Now it's time to see what happens when someone else tries to install and use your code via the package registry.  Find someone who is willing to test your project.  It can be someone in the course, or a friend not taking this course.  I would recommend that you choose a fellow developer, though, so you don't have to explain the basics of using your chosen programming language, tools, or ecosystem.

Set up a call with your friend over MS Teams and get them to share their screen with you.  Now point them at your `README.md` file.  Ask them to read the instructions and try to follow it says.  Ask them to narrate what they are doing as they work through your README and take notes about what they have trouble with, what is confusing, missing info, etc.  The goal is to use your project on their machine.  A secondary goal is to find "bugs" in your README so you can fix things for future users.

**NOTE: try to observe but not guide them beyond what your README says.  If the README is unclear, you can help them, but make notes about problems they encountered and corrections you need to make.**

When they are done, ask them for feedback about the process and any things that they found difficult or missing.  Make notes so you can update your README.  

## Step 7. Update Developer Docs to Include User Testing Feedback

Based on the feedback you got in the previous step, update your README so that it includes the necessary information a user would need to install and use your project. You may also find that you need to update your release to include files, dependencies, or otherwise modify what a user installs.

When you have updated your README, push it to GitHub.

## Step 8. (Optional) Automate your Release Process with GitHub Actions

Just as you did with automating your tests, you can also automate your release process via GitHub Actions.  Depending on your chosen package registry, research and implement the steps necessary to automate a new release whenever you push a new tag to your `main` branch.

## Step 9: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which release tool and package registry did you choose?  Provide links to everything you mention.
- What was the process for creating a release?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did you learn while doing your release?  Did you have any "aha!" moments or get stuck?
- How much did you have to alter your code, files, build, etc. to use the chosen package format and registry?
- How did the User Testing session with your partner go?  Describe what it was like, where they got stuck, and how you corrected the problems.
- How do users install and use your project now that it has been released?  Provide links and some instructions.

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Your Release on the chosen Package Registry (URL)   |
|---------------|-------------------------|-----------------------------------------------------|
| Majd Al Mnayer | [OptimizeIt Is Unleashed!](https://dev.to/majd_almnayer_2101/optimizeit-is-unleashed-3agm) | https://www.npmjs.com/package/optimizeit |
| Aryan Khurana | <https://aryank1511.hashnode.dev/from-dev-to-deployment> | <https://pypi.org/project/gh-echo/> |
| Nonthachai Plodthong | [Chat-minal dispatched](https://dev.to/fadingna/simplifying-package-distribution-with-setuptools-and-pyprojecttoml-38in) | https://pypi.org/project/chat-minal/1.0/ |
| Abdullah Al Mamun Fahim | [Explainer.js Release 1.0.0](https://dev.to/aamfahim/explainerjs-release-100-1f1b) | https://www.npmjs.com/package/explainer.js |
| Uday Rana | https://dev.to/udayrana/publishing-to-npm-for-the-first-time-59ch | https://www.npmjs.com/package/@uday-rana/codeshift |
| Anh Chien Vu | [Production Release Workflow](https://dev.to/anhchienvu/vshell-production-release-workflow-48bm) | https://www.npmjs.com/package/vshell|
| Bregwin Jogi | [Publish to NPM](https://dev.to/bregwin/how-to-publish-your-nodejs-package-to-npm-2gc3) | https://www.npmjs.com/package/refactorcode |
| Cleo Buenaventura | [Releasing GENEREADME](https://dev.to/cleobnvntra/releasing-genereadme-v100-4fi5) | https://www.npmjs.com/package/genereadme |
| Theo | [My First Publish to crates.io (and cross compilation)](https://dev.to/theoforger/my-first-publish-to-cratesio-and-cross-compilation-3a6o) | https://crates.io/crates/mastermind-cli |
| Harshil | https://dev.to/harshil_patel/publishing-resume-enhancer-to-pypi-372l | https://pypi.org/project/resume-enhancer |
| Peter Wan | [Re-publishing gimme_readme to npm with GitHub Actions](https://dev.to/peterdanwan/re-publishing-gimmereadme-to-npm-with-github-actions-23cd) | <https://www.npmjs.com/package/gimme_readme> |
| Krinskumar Vaghasia | [Blog](https://dev.to/krinskumar/releasing-my-open-source-project-4aa) | [package](https://www.npmjs.com/package/scrappy-cli) 
| Arina Kolodeznikova | [Publishing ADDCOM!](https://dev.to/arilloid/publishing-addcom-26fn) | https://pypi.org/project/addcom/
| Christian Duarte | [Lab 9 - NPM Release](https://dev.to/cduarte3/lab-9-npm-release-32mj) | https://www.npmjs.com/package/f2read
| Liam Hutchinson | [lab 9](https://dev.to/mpalhutchinson/week-12-lab-9-packaged-release-1l5o) | https://www.npmjs.com/package/auto-readme-liam
| Henrique Sagara | [ReadmeGenie Release](https://dev.to/htsagara/readmegenie-is-ready-for-you-automating-releases-with-github-actions-4fmn) | [ReadmeGenie 1.0.0](https://test.pypi.org/project/ReadmeGenie/)
| Hyunjin Shin | [Blog Post](https://dev.to/jinger-ale/osd600-lab09-1d6a) | [Code-Mage 1.1.2](https://pypi.org/project/code-mage/)
| Lily Huang | [Blog](https://vriskaserket2.wordpress.com/2024/11/22/lab-9/) | [npm](https://www.npmjs.com/package/rat-assistant) |
| Mayank Kumar | [Blog](https://dev.to/mayankpareek/releasing-dev-mate-cli-on-npm-3bnn) | https://www.npmjs.com/package/dev-mate-cli
| Kannav Sethi | [Blog](https://dev.to/kannav02/publishing-my-tool-55kd) | https://www.npmjs.com/package/dialect-morph 
| Aldrin Fernandez | [Publishing to npm!!](https://dev.to/aldrin312/publishing-to-npm-153i) | https://www.npmjs.com/package/autocomment |
| Adam Davis | [Releasing a Package](https://dev.to/add00_3/releasing-a-package-2j44) | https://www.npmjs.com/package/docbot |
| Rong Chen | [blog](https://dev.to/elisassa/osd-lab9-1mob) | https://pypi.org/project/code-formatter-advisor/ |
| Vinh Nhan | [Blog](https://dev.to/vinhyan/choosing-npm-for-release-management-5047) | [barrierless - npm](https://www.npmjs.com/package/barrierless) |
| Madhur Saluja | [Blog](https://dev.to/msaluja/completing-lab-9-releasing-code-complexity-pro-477k) | https://pypi.org/project/code-complexity-pro/1.1.2/|
| Fahad Ali Khan | [Blog](https://dev.to/fahadalikhanca/streamlining-c-project-releases-with-cmake-and-vcpkg-225p) | [PR to Vcpkg](https://github.com/microsoft/vcpkg/pull/42334) |
| Amir Mullagaliev | [PolyglotCode Published, But...](https://dev.to/amullagaliev/polyglotcode-published-but-3nni) | [Maven Central Repository](https://central.sonatype.com/artifact/io.github.mulla028/PolyglotCode) |
| Ajo George | [Blog](https://dev.to/ajogseneca/docbot-is-out--3c5n)| https://pypi.org/project/docbot-ai/ |
|Tasbi Tasbi| [Blog](https://dev.to/tasbi03/my-aha-moment-packed-journey-to-releasing-readcraft-3im1) | https://pypi.org/project/readcraft/ |
|Inderpreet Singh Parmar| [Blog](https://dev.to/inder4code/releasing-tailor4job-via-npm-4h7l) | [NPM Package] (https://www.npmjs.com/package/tailor4job) |