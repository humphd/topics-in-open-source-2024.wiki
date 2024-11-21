# Lab 8

## Due Date

Friday November 15 by Midnight. 

## Overview

This week we are focused on managing project complexity through the use of Continuous Integration (CI) Pipelines, Test Automation, and reproducible environments. We will build on the work you did writing tests in Lab 7, and use automated ways to run our tests, and systems to continually guarantee that these tests are run before we merge or ship new versions.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with [GitHub Actions Workflows](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions), and also learn about test coverage.

**NOTE: if you have already set up CI in your repo, you can do steps 4, 5, and 6 instead**

## Step 2: Add Continuous Integration

### What is CI?

Our test framework has been integrated and we've written a number of tests, but so far they only run if you remember to run them.  Developers are human and make mistakes.  It's easy to forget to run the tests before pushing new code or merging a pull request.  What if that new code breaks our tests?

A central idea of testing on a large project is that no developer is ever allowed to **break the main branch**.  If someone's changes would break the tests, we can't merge them; if we do, we'll introduce a bug that will derail the work of other developers on the project until it gets fixed, and also affect users.

To help us keep the default branch working at all times, we need to add Continuous Integration (aka CI) to our project.  CI is a method whereby we build and run our tests (i.e., integrate everything in our project) automatically whenever anything is pushed to the repo, or a new pull request is made.  With CI we do this *continually* and ideally on every change.  This lets us monitor the effect of a given change and assess its quality.  

For CI to work, we need dedicated machines to be available to checkout our code, build it, and run our tests.  We could set up our own machines and have them listen for various events on GitHub in order to trigger a build; or we can use any number of existing CI cloud providers who will do this for us.  Many of these are free for open source developers.

### GitHub Actions

GitHub provides its own CI service called [GitHub Actions](https://github.com/features/actions).  Actions allow us to automate workflows in response to events in a GitHub repo (e.g., merging to main, creating a pull request, etc).

We can [add a GitHub Action via the GitHub UI for our repo](https://docs.github.com/en/free-pro-team@latest/actions/guides/setting-up-continuous-integration-using-workflow-templates).  Doing so will create a new file [YAML file](https://learnxinyminutes.com/docs/yaml/) with information about when to trigger the action, and which steps to perform.

You can read more about how to create a CI workflow for your language using these GitHub guides:

* [Building and testing Node.js](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs#running-on-a-different-operating-system)
* [Building and testing Python](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-python)
* [Building and testing Java with Maven](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-maven), [Building and testing Java with Gradle](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-gradle), or [Building and testing Java with Ant](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-ant)
* [Building and testing .NET](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-net)
* [Building and testing Swift](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-swift)

There are also [starter workflow files for many other languages](https://github.com/actions/starter-workflows/tree/main/ci), including [dotnet core](https://github.com/actions/starter-workflows/blob/main/ci/dotnet-core.yml), [C/C++](https://github.com/actions/starter-workflows/blob/main/ci/c-cpp.yml), [Rust](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml), [Go](https://github.com/actions/starter-workflows/blob/main/ci/go.yml), etc.

### Create a GitHub Actions Workflow

In your repo, create a GitHub Actions Workflow that runs your tests.  It should be triggered `on` any `push` to your default branch (e.g., `main`), and for any `pull_request` to your default branch.  You can add, edit, and commit the file directly in GitHub.  When you do, it should trigger a build that you can inspect in the Actions tab of your repo.

NOTE: if you commit the `.yml` workflow file via the GitHub web page, make sure you `git pull origin master` to your local repo so that you also get this change on your local machine's repo!

## Step 3. Create a Pull Request to Test your CI

To make sure that our CI workflow is correct, we'll try creating a pull request against our own repo.

Pick a third area of your code that needs some tests, for example another function.  Create a new branch for this work (e.g., `add-more-tests`) and write your new tests.  Use your coverage tool to help you know when you've done enough work.

When all of your tests are passing, commit your new test cases to the `add-more-tests` branch, and push this branch to your `origin` (don't merge it to master):

```sh
$ git push origin add-more-tests
```

When this completes, git will let you create a new Pull Request (or you can do it manually via the GitHub UI).  Create a pull request from your `add-more-tests` branch to your `main` branch.

NOTE: this might seem odd to you--why would I ever make a pull request to my own repo?  As strange as this sounds, it's often done in projects where a community of developers is working, and one of the people owns the repo.  This allows the owner to also have their code reviewed and go through CI.

In GitHub, make sure your pull request has [triggered your CI workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow), and you have a report of whether it is running, passed, or failed.  If you don't see this in the pull request, something is wrong in Step 2, and you should go back to investigate.

If you do see your CI workflow being run, congratulations!  Try making another commit that breaks the tests (e.g., make a new commit on your branch that breaks the logic in your function, so the tests will fail).  Push this broken commit to GitHub and watch your CI build to make sure it fails as you expect.  Go and inspect the workflow's logs to see the error message that your tests produced.  Does it make sense to you?

Once you can confirm that a failed test will break your CI workflow, and know how to inspect the logs, make another change to fix the failing test and push it.  Confirm that this change fixes the CI and everything is green.

Once you have successfully passed, failed, and passed CI again, go ahead and merge your pull request to master.

## Step 4. Add Tests to Another Project

Now that you've done all the hard work of setting up automated tests, code coverage, and CI, you might as well include more more tests!

For this step, find a partner in the class and send each other a pull request that adds one more test case to their project.  If you're feeling brave, pick a partner that uses a different language/framework than you.  It's great to get experience writing tests in different environments.

Work with your partner to figure out which function or file you should add tests for, and read their `CONTRIBUTING.md` document to learn how to use their testing tools.  If anything is unclear to you, file issues to have the owner improve their repo's documentation.

Do all of your work in a separate branch and send a pull request when you are finished and the tests run locally.  Make sure that GitHub's CI runs the pull request's new tests and passes before this gets merged.  If anything fails or needs fixing, do that in the pull request by adding more commits.

## Step 5. (Optional) Integrate your Linter to the CI Workflow

In the same way that we added automated testing to our CI workflow, you can also add a command line script to run your linter and other static analysis tools.  You might do this by overloading your `test` script to call both the linter and your test runner one after the other; or you might add a dedicated script just for the linter.

Many projects run linters before the automated tests, and a successful CI build will mean passing all lint and test conditions.  This is done to help developers remember to run the linting steps, and avoid merging silly typos and bugs that could be easily caught at development time.  It also reduces the amount that a reviewer has to do, since they know that linting and test cases are being checked by the CI machines.

## Step 6. (Optional) Development Containers

While you're creating a reproducible testing environment, why not also create a reproducible development environment!  GitHub, Gitpod and other providers support running [Dev Containers](https://code.visualstudio.com/docs/devcontainers/create-dev-container) within [GitHub Codespaces](https://docs.github.com/en/codespaces).  A Dev Container is a pre-configured development environment you can run inside a Docker container, either locally, or remotely in a cloud instance (e.g., on GitHub Codespaces). By setting up a dev container for your project, you make it as simple as clicking one button for a new developer to start working on the code.

Follow the instructions to [create a dev container](https://code.visualstudio.com/docs/devcontainers/create-dev-container) for your repo and try running it in VSCode locally, then add [Codespaces](https://docs.github.com/en/codespaces/managing-codespaces-for-your-organization/enabling-or-disabling-github-codespaces-for-your-organization) to your repo.

See if you can get a friend to make a change to your project using only GitHub Codespaces and your dev container.

## Step 7: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- How did you set up your GitHub Actions CI Workflow?  What did the YAML for this workflow look like?
- How did your partner's repo and testing setup differ from yours?  What was it like writing tests for a project you didn't create?
- What do you think of CI now that you've set it up for yourself?
- If you did the optional challenges, talk about how that went and what you learned.

When you have completed all the requirements above, please add your details to the table below.

| Name | Blog Post (URL)| Your Repo's Successful GitHub Actions Run (URL)| Testing PR to Another Repo |
|------|----------------|------------------------------------------------|----------------------------|
| Majd Al Mnayer | [GitHub Workflows: The First Line of Defense](https://dev.to/majd_almnayer_2101/github-workflows-the-first-line-of-defense-4lck) | [CI Workflow](https://github.com/Mounayer/OptimizeIt/actions/runs/11768528626) | https://github.com/cleobnvntra/genereadme/pull/19 |
| Nonthachai Plodthong | [Python Guard](https://dev.to/fadingna/python-github-guards-31n7) | [PR-CI Passed](https://github.com/fadingNA/chat-completion-api/actions/runs/11769717656) | [PR Resume Enhancer](https://github.com/hpatel292-seneca/ResumeEnhancer/pull/27) |
| Abdullah Al Mamun Fahim| [Making CI pipeline for Explainer.js](https://dev.to/aamfahim/making-ci-pipeline-for-explainerjs-gk8) | [CI](https://github.com/aamfahim/explainer.js/actions/runs/11769002263) | [PR](https://github.com/Add00/DocBot/pull/16) |
| Henrique Sagara | [Blog Post](https://dev.to/htsagara/implementing-cicd-for-readmegenie-5d1n) | [CI Workflow](https://github.com/HTSagara/readme_genie/actions/runs/11784991078/job/32825297630) | [PR](https://github.com/tasbi03/ReadCraft/pull/17)|
| Peter Wan | [From Jest to Pytest: A JavaScript Developer's Journey into Python Testing](https://dev.to/peterdanwan/-from-jest-to-pytest-a-javascript-developers-journey-into-python-testing-gl0) | [CI lint & test workflows pass](https://github.com/peterdanwan/gimme_readme/commit/6b0a0bab5fdc8860981738513e2249a8b515fd19) | [PR to Aryan's `github-echo` repo](https://github.com/AryanK1511/github-echo/pull/54)| 
| Anh Chien Vu | [Implementing a CI Pipeline for VShell with GitHub Actions](https://dev.to/anhchienvu/implementing-a-ci-pipeline-for-vshell-with-github-actions-ei1) | [CI workflows pass](https://github.com/AnhChienVu/VShell/commit/dbb861f3053ac3ed16a0d227d0d078f5593100c7) | [PR to Mayank Kumar's `div-mate-cli` repo](https://github.com/mayank-Pareek/dev-mate-cli/pull/19)| 
| Uday Rana | [Managing Software Project Complexity with Development Containers and Continuous Integration](https://dev.to/udayrana/managing-software-project-complexity-with-development-containers-and-continuous-integration-fp5) | [uday-rana/codeshift/actions/runs/11787423370](https://github.com/uday-rana/codeshift/actions/runs/11787423370) | [Kannav02/DialectMorph/pull/31](https://github.com/Kannav02/DialectMorph/pull/31)
| Lily Huang | [CI](https://vriskaserket2.wordpress.com/2024/11/13/github-actions/) | [actions](https://github.com/lilyhuang-github/rat-assistant/actions/runs/11809067877/job/32898729785) | [pr](https://github.com/AnhChienVu/VShell/pull/22) |
| Theo | [Automated Testing and Dev Containers!](https://dev.to/theoforger/automated-testing-and-dev-containers-1i59) | [CI Workflow](https://github.com/theoforger/mastermind/actions/runs/11809323889) | [mulla028/PolyglotCode#15](https://github.com/mulla028/PolyglotCode/pull/15) |
| Mayank Kumar | [Setting up CI](https://dev.to/mayankpareek/setting-up-continuous-integration-ci-for-dev-mate-cli-19ea) | [CI Workflow Run](https://github.com/mayank-Pareek/dev-mate-cli/actions/runs/11806835449/job/32892289710) | [PR to VShell](https://github.com/AnhChienVu/VShell/pull/21) |
| Cleo Buenaventura | [Implementing CI with GitHub Actions Workflow](https://dev.to/cleobnvntra/implementing-ci-with-github-actions-workflow-3oh4) | [CI Workflow](https://github.com/cleobnvntra/genereadme/actions/runs/11768352966) | https://github.com/Mounayer/OptimizeIt/pull/18 |
| Vinh Nhan | [Blog](https://dev.to/vinhyan/setting-up-a-github-actions-ci-workflow-206i) | [CI Workflow](https://github.com/vinhyan/barrierless/actions/runs/11828046249) | [PR](https://github.com/brokoli777/RefactorCode/pull/13) |
| Krinskumar | [Blog](https://dev.to/krinskumar/adding-ci-tests-for-my-open-source-3j6j) | [CI Workflow](https://github.com/KrinsKumar/Scrappy/actions/runs/11788058252/job/32834479587) | [PR](https://github.com/Elisassa/Code-Formatter-Advisor/pull/9) |
| Amir Mullagaliev | [BLOG](https://dev.to/amullagaliev/ci-github-action-workflow-52aj) | [CI Workflow](https://github.com/mulla028/PolyglotCode/actions/runs/11825529405) | [theoforger/mastermind#22](https://github.com/theoforger/mastermind/pull/22)
| Hyunjin Shin | [BLOG](https://dev.to/jinger-ale/osd600-lab08-he6) | [CI Workflow](https://github.com/gitdevjin/code-mage/actions/runs/11831363199) | [Pull Request](https://github.com/arilloid/addcom/pull/10)
| Harshil Patel | [BLOG](https://dev.to/harshil_patel/automating-testing-my-journey-with-github-actions-ci-pipelines-and-test-automation-1fon)| [CI Workflow](https://github.com/hpatel292-seneca/ResumeEnhancer/actions/runs/11786153859/job/32828870368) | [Pull Request](https://github.com/fadingNA/chat-completion-api/pull/22)
| Liam Hutchinson | [blog](https://dev.to/mpalhutchinson/week-11-lab-8-ci-with-github-actions-3o5h) | [CI Workflow](https://github.com/mpa-LHutchinson/Auto-README/actions/runs/11862557905) | [PR](https://github.com/ajogseneca/DocBot/pull/16)
| Rong Chen | [BLOG](https://dev.to/elisassa/building-robust-projects-with-github-actions-and-collaborative-testing-3ci5) | [CI Workflow](https://github.com/Elisassa/Code-Formatter-Advisor/actions/runs/11862794707) | [Pull Request](https://github.com/KrinsKumar/Scrappy/pull/12)
| Aldrin Fernandez | [Implement CI Workflow](https://dev.to/aldrin312/ci-workflow-13m7)| [CI Workflow](https://github.com/aldrin312/AutoCommentingTool/actions/runs/11824257656) | [Pull request](https://github.com/MadhurSaluja/Code-Complexity-Pro/pull/16)
| Bregwin Jogi | [Adding CI to my Project](https://dev.to/bregwin/adding-continuous-integration-to-my-project-5cbl)| [Passed CI Workflow](https://github.com/brokoli777/RefactorCode/actions/runs/11865685226) | [Pull request](https://github.com/vinhyan/barrierless/pull/25)
| Ajo George | [Blog](https://dev.to/ajogseneca/lab-08-continuous-integration-ci-518f) | [CI Workflow](https://github.com/ajogseneca/DocBot/actions/runs/11866100403) | [PR](https://github.com/mpa-LHutchinson/Auto-README/actions/runs/11866442338)
| Christian Duarte | [BLOG](https://dev.to/cduarte3/lab-8-24kh) | [CI Workflow](https://github.com/cduarte3/f2read/actions/runs/11829323648) | [Pull Request](https://github.com/mpa-LHutchinson/Auto-README/pull/13) |
| Adam Davis | [Continuous Integration and Continuous Learning](https://dev.to/add00_3/continuous-integration-and-continuous-learning-16fg) | [CI Workflow](https://github.com/Add00/DocBot/actions/runs/11825489347/job/32949367973) | [Pull Request](https://github.com/cduarte3/f2read/pull/17) |
| Tasbi Tasbi | [Blog](https://dev.to/tasbi03/navigating-the-ci-seas-a-tale-of-mocking-files-and-testing-stranger-code-1nle) | [CI Workflow](https://github.com/tasbi03/ReadCraft/commit/163071a4e09a5dc834f731183767c7d21ef72056) | [Pull Request](https://github.com/HTSagara/readme_genie/pull/19) |
| Arina Kolodeznikova | [Automated Testing with Pytest](https://dev.to/arilloid/automated-testing-with-pytest-2c9g) | [Successful CI Workflow Run](https://github.com/arilloid/addcom/actions/runs/11864308856)| [Pull Request #17](https://github.com/gitdevjin/code-mage/pull/17)
| Kannav Sethi | [CI and Dev Containers](https://dev.to/kannav02/ci-and-dev-containers-3c0e) | [Successful CI Workflow Run](https://github.com/Kannav02/DialectMorph/actions/runs/11809494618/job/32899878680)| [Pull Request #39](https://github.com/uday-rana/codeshift/pull/39)
| Madhur Saluja | [Blog](https://dev.to/msaluja/setting-up-ci-and-writing-tests-for-collaborative-development-48g6) |[CI](https://github.com/MadhurSaluja/Code-Complexity-Pro/actions/runs/11866760915/job/33073958505) | [PR](https://github.com/aldrin312/AutoCommentingTool/pull/15)
| Fahad Ali Khan| [Continuous Integration with GitHub Actions](https://dev.to/fahadalikhanca/continuous-integration-with-github-actions-4f3j)| [workflow run](https://github.com/Fahad-Ali-Khan-ca/EnglishFormatter/actions/runs/11952129614)  | [PR](https://github.com/InderParmar/Tailor4Job/pull/11)
| Inderpreet Singh Parmar| [Implementing GitHub Actions CI Workflow for Tailor4Job
](https://dev.to/inder4code/implementing-github-actions-ci-workflow-for-tailor4job-3pic)| [workflow run](https://github.com/InderParmar/Tailor4Job/actions/runs/11926757802)  | [PR](https://github.com/Fahad-Ali-Khan-ca/EnglishFormatter/pull/11)
