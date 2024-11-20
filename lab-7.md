# Lab 7

## Due Date

Friday November 8 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of Automated Testing.  Software testing is a huge subject, and should really be its own course (or multiple courses!).  Learning to write good test cases, and more, learning to write testable code, takes a lot of practice. It takes experience to understand many of the ways that software can fail, and how to defend against it.

Testing helps a large community of developers (or even a single developer) keep a piece of software evolving in the right direction.  Without tests, it's easy to break existing code, introduce unexpected bugs, or ignore important edge cases.  At first, testing our software manually seems feasible.  However, manual approaches quickly break down as the software grows in size and complexity.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software testing
- unit testing and integration testing

For this lab you will are asked to work on your own 0.1 project repo.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Choose and Set Up a Testing Framework

Begin by doing some research to choose a testing framework to use in your project.  Sometimes the language or libraries you use will dictate an obvious choice.  Other times you need to decide among a series of options.  For this lab, I would recommend that you choose the most obvious/popular choice for your language/platform.  This will help you find examples, documentation, and StackOverflow responses to questions you might also have.

Here are some suggested resources for picking your testing framework:

* Node.js: use one of Jest, Vitest, etc. see [The Best Testing Tools for Node.js](https://developer.okta.com/blog/2020/01/27/best-nodejs-testing-tools)
* Python: use one of pytest, nose, unittest, etc. see [Getting Stated with Testing in Python](https://realpython.com/python-testing/)
* Java: JUnit is probably the most popular, but you can try something else if you want, see [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/)
* C#: use one of xUnit, NUnit, MSTest, etc. see [Testing in .NET](https://docs.microsoft.com/en-us/dotnet/core/testing/)
* Go: use the standard library's `testing` package, and/or add Testify for assertions, etc. see [Exploring the landscape of Go testing frameworks](https://bmuschko.com/blog/go-testing-frameworks/)
* C++: use something like [Google Test](https://github.com/google/googletest) or another similar tool.

Once you have made your choice, **create a `testing` branch and set up your framework**.  Read the documentation for your chosen framework.  You might also find it helpful to look at other open source projects that are similar to your project and use this framework.

When you are able to run the test framework in your project, commit your work to the `testing` branch and proceed to the next step.

## Step 2: Write Your First Test

Choose the simplest area of your code that you can to begin testing.  I would recommend choosing a basic function or method that you can use to write unit tests.  Follow the guidelines for your chosen testing framework to add a new test file for this function and add some test cases.

In your test cases, consider the following:

- If the function accepts multiple arguments, create separate test cases for the various combinations of arguments.  For example, if the function accepts a string and an optional boolean, you should have a test case for a string being passed *with* the boolean argument, and another for the case that it is omitted.
- Consider the code paths through your function.  Do you have any conditionals (`if` statements, ternary operators, etc.)?  If so, make sure you write test cases that cover all pathways through your code.  Typically this means passing different types of data to the function, result in specific choices being made within the function's implementation.
- Consider the possible "good" values your function might accept.  If it takes a number, what does a valid number look like?  Write cases for these "good" values.  Try not to repeat the same code over and over again (e.g., don't write a test for 7, 8, and 9, since they all do essentially the same thing).
- Consider the possible "bad" values your function might encounter.  If you accept a reference to an object, what happens if you get `null` instead?  If you accept an array, what happens if the array is empty?  If you accept a string, what happens if it is empty?  What happens if properties are missing on an object?  Try to think like a pessimist and consider all the ways the world might conspire to break your function.
- Consider the proper return type of your function (if any).  Given a particular set of input, what do you expect to get back?  Write test cases that cover all possible "good" return values.
- Consider any extreme error cases.  For example, does your function `throw` in certain conditions?  Write test cases that cause it to throw, and check that it did.  Make sure your function fails in the way you expect.

Even a small function will often have a half-dozen or more test cases that are necessary in order to prove that it works as expected.  Try not to go overboard and write too much testing code; but find a balance, such that you know your function works for the cases you've considered.

Run your test runner and make sure that your test is executed.  Did any tests fail?  Fix the tests or code (or both) so that things work as you expect.  Do no tests fail?  Try changing your function to confirm that the tests do in fact fail when things break.

After you are satisfied that things work, run your tests one last time to make sure everything passes, then commit your work to the `testing` branch and proceed to the next step.

## Step 2b: (Optional) Test Runner Improvements

Running your tests can become tedious if you have to always run every test.  What if you are working on a particular file/function, and want to run a single test over and over again while you fix a bug?

Find a way to run a single test or test file.

Find a way to have your test runner ***watch*** for changes and run tests automatically when the test or source code is updated.

Document how to do both of these in your `CONTRIBUTING.md` file.

## Step 3: Test the Core of your LLM app

Your LLM app is designed to pass input data and a prompt to an LLM and return or write text files.  For the purposes of writing tests, you should mock the interaction with your LLM.

Mocking an LLM HTTP response is a simple way to make your tests reproducible.  Instead of relying on a third-party response from a real LLM, which can fail for many reasons (e.g., out of credits, rate limited, invalid API key), you will make your tests work with a fake version of the LLM's API.

The basic process works like this:

- you "capture" the body of a successful JSON response you want to emulate during your testing.  You can do this by `console.log()`'ing it in your code, or using more powerful tools for capturing HTTP responses.  I'd recommend keeping it simple to start.
- you then pick an HTTP mocking solution for your language and environment.  There are many, from [nock](https://www.npmjs.com/package/nock) to [MockServer](https://mock-server.com/mock_server/running_mock_server.html) to [HTTPMock](https://httpmock.rs/server/standalone/).  These mock HTTP servers let you configure a URL and give it a response to return (your captured response from above).
- have your tests use the mock HTTP server vs. the real one during testing

Your first test should allow you to prove that the LLM produces the output you expect, which should be the fake response.  This way, we can test your code vs. the LLM.

Writing this test might require you to restructure your existing code: your program is currently designed to be run as a CLI tool, manually by a person.  However, when we write tests, we usually want to work with classes, objects, or functions automatically in code.  If you write your code so that it is broken up into functions/classes that can be included in your tests, it makes it easier to write tests.  For example, instead of working directly with the CLI parser, you might use the functions that parse and generate HTML directly in your tests.

A central question that good developers ask of their code is, "How will I test this?"  Often the answer requires refactoring in order to break up large pieces of code and expose the bits that we need to access in tests.

Remember: tests should be small.  Don't write a test that tests ***everything***.  Slowly work toward testing everything by testing all the little things one by one.  Eventually you'll have covered everything.

## Step 4. Update Developer Docs to Include Testing Details

Update your project's `CONTRIBUTING.md` file to include information about running your test framework and how you want people to organize and write tests in your project.  The easier you make it for developers to include tests, the more likely it is that they will.

## Step 5: (Optional) Add Code Coverage Analysis

It's important to make sure that you are including test cases for as many code paths as possible.  However, how do you know when you're done?  How many test cases are enough? 10? 100? 1000!?

The truth is "it depends."  Instead of guessing we need a way to analyze our tests and implementation code, and determine how much coverage we have; that is: how much of our implementation is being executed during our test run, and more importantly, which parts are being missed?  If we know the lines that are being missed, writing a test to add coverage is often fairly trivial (e.g., an `if-else` block that checks for a variable being `true` or `false` might only require us to pass `false` as an argument).

Research a code coverage approach for your chosen testing framework.  There isn't one way to do this for all programming languages, so you'll need to find the appropriate tools to use and integrate with your project.  You should be able to run a script or command and have a coverage report generated for you.  This might be plain text or an HTML file or something else.  Typically we do **not** include this report in git (i.e., add a [`.gitignore` file](https://git-scm.com/docs/gitignore) and include the filename(s) or folder(s) to exclude), since the coverage information is generated.

When you are able to run your coverage command/script and generate a report, determine if there are any obvious test cases you should add for your two test cases above.  Did you miss any code paths?  Are any lines of code being missed?

## Step 6: Merge testing to master

When you're done, **squash and merge** your `testing` branch into your main branch.  This means doing something like the following:

```sh
# switch to the testing branch
$ git checkout testing
# do an interactive rebase on master and squash your commits into a single commit
$ git rebase master -i
# switch over to the master branch 
$ git checkout master
# merge the testing branch into master doing a fast-forward merge (no merge commit)
$ git merge --ff-only testing
# push this new work up to GitHub
$ git push origin master
```

Once you have confirmed that all of your testing code and tests have been included on your project's `master` branch on GitHub, you can proceed to the next step.

## Step 7: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which testing framework/tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- How did you handle LLM response mocking?
- What did you learn while writing your test cases?  Did you have any "aha!" moments or get stuck?
- Did your tests uncover any interesting bugs or edge cases?
- What did you learn from this process?  Had you ever done testing before?  Do you think you'll do testing on projects in the future?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Testing commit |
|---------------|-------------------------|----------------|
| Majd Al Mnayer   | [Testing & Mocking With Jest!](https://dev.to/majd_almnayer_2101/testing-mocking-with-jest-5ok) | [cebe42c](https://github.com/Mounayer/OptimizeIt/commit/cebe42c7799844c740d131456d709ce90d238312)|
| Inderpreet Singh Parmar   | [BLOG](https://dev.to/inder4code/deep-dive-into-testing-and-tooling-insights-from-lab-7-58o2) | [e024ecb](https://github.com/InderParmar/Tailor4Job/commit/e024ecb26cd134951a83c7042dd7faf9c41da7c7)|
| Nonthachai Plodthong | [unittesting with ChatMinal](https://dev.to/fadingna/unittesting-chatminal-57fc) | [a92b1ff](https://github.com/fadingNA/chat-completion-api/commit/a92b1fff9a954bdb8f29ca518261ee6625a3d70f) |
| Harshil Patel | [Automated Testing Made Simple: Setting Up and Exploring pytest](https://dev.to/harshil_patel/automated-testing-made-simple-setting-up-and-exploring-pytest-13bc) | [95b7f7b](https://github.com/hpatel292-seneca/ResumeEnhancer/commit/95b7f7b16b1d0423c4dd7c4e19be5cdd94f81293) |
| Lily Huang | [Automatic tesitng](https://vriskaserket2.wordpress.com/2024/11/06/automated-tests/)|[7c3647c](https://github.com/lilyhuang-github/rat-assistant/commit/7c3647ca690396380ec71b0799ea86ad75a14f1f)
| Anh Chien Vu | [A starting point into Test-Driven Development](https://dev.to/anhchienvu/testing-vshell-a-starting-point-into-test-driven-development-ila)|[f5ccf6d](https://github.com/AnhChienVu/VShell/commit/f5ccf6d94cc4c185c3c8535a887c15599abfa344)
| Abdullah Al Mamun Fahim | [Adding Jest To Explainer.js](https://dev.to/aamfahim/adding-jest-to-explainerjs-50f)|[7edc2ab](https://github.com/aamfahim/explainer.js/commit/7edc2ab96133812f01f1a8ff3bfc32c0d9b8441d)
| Ajo George | [BLOG](https://dev.to/ajogseneca/testing-docbot-with-unittest-4ed4)|[d681735](https://github.com/ajogseneca/DocBot/commit/d681735dbdeeb29d10d220e5bac701aadf2f4db0)
| Henrique Sagara | [Implementing Unit Testing in ReadmeGenie](https://dev.to/htsagara/implementing-unit-testing-in-readmegenie-1jcj) | [a091c3b](https://github.com/HTSagara/readme_genie/commit/a091c3b52a33134d462d50d1018f2a410bfba279)|
| Hyunjin Shin | [Lab 07 Blog Post](https://dev.to/jinger-ale/osd600-lab-07-4l1o) | [e71dcef](https://github.com/gitdevjin/code-mage/commit/e71dcef555b8032d7204bd3fe159165d8a57fa8d)|
| Adam Davis | [Test Test Test](https://dev.to/add00_3/test-test-test-jp5) | [9ae863a](https://github.com/Add00/DocBot/commit/9ae863a6297e023e9b3ecfba7f547708d69eac3d) |
| Bregwin Jogi | [Testing Troubles with Jest](https://dev.to/bregwin/testing-troubles-with-jest-and-esm-and-how-to-fix-it-pae) | [a1f2ec1](https://github.com/brokoli777/RefactorCode/commit/a1f2ec18102be86353b54d6fa96798ed8a3feeb8) |
| Christian Duarte | [Lab 7 - Jest Testing](https://dev.to/cduarte3/lab-7-jest-testing-4072) | [f7457ef](https://github.com/cduarte3/f2read/pull/16/commits/f7457eff5fb35ce00e6c4d6c294f5315bff515e3) |
| Liam Hutchinson | [lab 7 blog](https://dev.to/mpalhutchinson/week-10-lab-7-automated-testing-6na) | [8094ed9](https://github.com/mpa-LHutchinson/Auto-README/commit/8094ed9ed863423da90b1557de58844c4e579fe5) |
| Aldrin Fernandez | [Unit testing and mock responses](https://dev.to/aldrin312/unit-testing-and-llm-mock-tests-17e4) | [46e0ce5](https://github.com/aldrin312/AutoCommentingTool/commit/46e0ce581935e3f5a99698b067b5503f4a053edd) |
| Mayank Kumar | [Adding Jest](https://dev.to/mayankpareek/adding-jest-to-dev-mate-cli-1l1k) | [13034af](https://github.com/mayank-Pareek/dev-mate-cli/commit/13034afab16dcfb9d4ad864f0061ac4202db121d) |
| Rong Chen | [Blog](https://dev.to/elisassa/testing-framework-for-code-formatter-advisor-4hpg) | [2c8eba5](https://github.com/Elisassa/Code-Formatter-Advisor/commit/2c8eba573b07b7df3136ff5bf7dc22474efcceab) |
| Theo | [Automated Testing with Rust](https://dev.to/theoforger/automated-testing-with-rust-4o1g) | [ea80435](https://github.com/theoforger/mastermind/commit/ea8043567ebffc474097759e38d6270df9715bf5) |
| Krinskumar Vaghasia | [blog](https://dev.to/krinskumar/adding-tests-in-my-first-open-source-project-4586) | [commit](https://github.com/KrinsKumar/Scrappy/commit/8ca4536a465c53319dd2d3df76bd34eaa9c3ba14)
| Tasbi Tasbi | [blog](https://dev.to/tasbi03/testing-readcraft-the-epic-adventure-of-bugs-mocks-and-merge-mishaps-104j) | [commit](https://github.com/tasbi03/ReadCraft/commit/6c2c7cadc6e4ae5d7bf1955c82b07054b39951c5)
| Arina Kolodeznikova | [Automated Testing with Pytest](https://dev.to/arilloid/automated-testing-with-pytest-2c9g) | [5e27557](https://github.com/arilloid/addcom/commit/5e27557e24edba7ef56a258ce3e00120df12cbc0)
| Madhur Saluja | [BLOG](https://dev.to/msaluja/writing-effective-tests-for-my-code-complexity-analyzer-a-deep-dive-d02) | [Commit](https://github.com/MadhurSaluja/Code-Complexity-Pro/commit/34e59633f64f6828122c08d44c7b55fc5addf2a1)|
| Aryan Khurana | <https://aryank1511.hashnode.dev/adding-test-cases-to-github-echo> | [0121879](https://github.com/AryanK1511/github-echo/commit/0121879048bcf43197c67da88293df19e181f1ed) |
| Cleo Buenaventura | progress | [8ff1438](https://github.com/cleobnvntra/genereadme/commit/8ff1438468ac141cb528f0c2519a06332fdb8c7e) |
| Peter Wan | [Testing LLM Applications: Misadventures in Mocking SDKs vs Direct HTTP Requests](https://dev.to/peterdanwan/testing-llm-applications-misadventures-in-mocking-sdks-vs-direct-http-requests-5dgi)|[df3a854](https://github.com/peterdanwan/gimme_readme/commit/df3a854cafbb5dbaf1bba857a9cda8840c737470)  |
| Kannav Sethi |https://dev.to/kannav02/testing-with-jest-18gm|[181fcb6](https://github.com/Kannav02/DialectMorph/commit/181fcb6279e6171cc223b4d1ca424a1116836c5e)  |
| Uday Rana | [Learning from My Own Tests](https://dev.to/udayrana/learning-by-writing-tests-15a0) | [dbf7bd3](https://github.com/uday-rana/codeshift/commit/dbf7bd3428c2fc200f3834175351123d4a876a60)
| Vinh Nhan | [A Guide to Setting Up Jest for JavaScript Testing with ESM](https://dev.to/vinhyan/a-guide-to-setting-up-jest-for-javascript-testing-with-esm-22m6) | [4b8f1dd](https://github.com/vinhyan/barrierless/commit/4b8f1ddc1b65df213b665bab5db288c51ca025ff)
| Amir Mullagaliev | [Testing](https://dev.to/amullagaliev/testing-2hi3) | [fc93ad5](https://github.com/mulla028/PolyglotCode/commit/fc93ad5d29a912ce8014738b9da1691720b6c9d2)
| Fahad Ali Khan | [Testing Frameworks in Action](https://dev.to/fahadalikhanca/testing-frameworks-in-action-a-deep-dive-into-automated-testing-for-englishformatter-50mj) | [0160d19](https://github.com/Fahad-Ali-Khan-ca/EnglishFormatter/commit/0160d193a5d33581b23e8904997f72b8ed431432)
