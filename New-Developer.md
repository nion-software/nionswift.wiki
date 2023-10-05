Welcome and thanks for your interest in becoming a Nion Swift core Python developer!

This page gives background requirements and suggested steps/reading for successfully contributing to Nion Swift as a core Python programmer.

If your background is in scientific application programming and not in computer science, you will find the [Contributing](Contributing) page more helpful.

## Requirements for a Core Python Developer

### Entry Level

- A degree in Computer Science, similar major, or similar experience, completed or in progress.
- Know basics of [Python programming](Python-Primer).
- Be excited about programming!
- Experience with GitHub issues and standard [Git workflows](https://guides.github.com/activities/forking/). Have a GitHub account.
- Willingness to work on open source. Your contributions will be licensed under the particular project's license (GPL, Apache).

### Expert Level

- A degree in Computer Science or similar major.
- Expertise in Python 3.11+.
- Ability to demonstrate a good development workflow ([see below](#typical-development-workflow)).
- An understanding of abstractions, object oriented programming, functional programming.
- Excellent UI design skills for addressing workflow, data acquisition, processing, and other user tasks.
- Knowledge of the differences between Python [threading](https://docs.python.org/3/library/threading.html), [asyncio](https://docs.python.org/3/library/asyncio.html), and [multiprocessing](https://docs.python.org/3/library/multiprocessing.html).
- Experience with [Python typing](https://docs.python.org/3/library/typing.html) (include generics) and use of [mypy type checker](http://mypy-lang.org/).
- Knowledge of [closures and how they appear in Python](https://en.wikipedia.org/wiki/Closure_\(computer_programming\)).
- Knowledge of [Python protocols](https://www.python.org/dev/peps/pep-0544/), which were introduced in Python 3.8.
- Experience with GitHub issues and standard [Git workflows](https://guides.github.com/activities/forking/). Have a GitHub account.
- A familiarity with the various Python distributions including Anaconda, conda-forge, PyPI, and PyPy.
- Ability to work in cross platform environments: Windows, macOS, Linux.
- Experience with NumPy (including indexing, broadcasting, and fancy indexing).
- Experience with SciPy, and Qt if they are used for your contributions.
- Willingness to work on open source. Your contributions will be licensed under the particular project's license (GPL, Apache).
- An aptitude for documenting complex architecture through both code and text.

## Steps for a New Developer

### General Note

Please [file issues](https://github.com/nion-software/nionswift/issues) for incomplete, inconsistent, difficult to understand, or out of date information for any of these steps. Feedback is important.

### Introductions

1. Browse the [Nion website](https://nion.com/) to understand Nion's electron microscope product.
1. Follow through the [Nion Swift QuickStart Guide](https://nionswift.readthedocs.io/en/latest/basic_use.html#basic-use).
1. Understand the purpose of Nion Swift and read the [User's Guide](https://nionswift.readthedocs.io/en/latest/index.html) (incomplete, but useful).
1. Meet the development team via email or zoom, trade contact information (email, chat, zoom, optionally phone).
1. Review expectations and state of the product with your mentor or manager.
<!-- Take a virtual tour of the Nion office (not yet available!). -->

### Try Out the Software

1. [Install a pre-packaged Nion Swift](https://nion.com/swift/downloads) and try to do some simple tasks.
1. Follow through the [Nion Swift QuickStart Guide](https://nionswift.readthedocs.io/en/latest/basic_use.html#basic-use) if not done already.
1. You can follow the (more complicated) [installation instructions]((https://nionswift.readthedocs.io/en/latest/installation.html#installation)) on macOS, Windows, or Linux.
1. Note: The downloadable version of Nion Swift cannot be easily used for development since it does not include a full Python environment, but it can be used to see how the user interface works.

### Development Environment

You'll need to install your favorite development environment. We use PyCharm, Visual Studio, and Spyder.

1. Install Nion Swift as a [Developer Installation](Developer-installation).
1. [Install](https://github.com/nion-software/nionswift/wiki/Developer-Installation#installing-the-microscope-simulator) Nion Swift [STEM simulator (Scanning Transmission Electron Microscope)](https://github.com/nion-software/nionswift-usim) from source and try it out.
1. [Run the integration tests](https://github.com/nion-software/nionswift/wiki/Developer-Installation#running-tests).
1. **Advanced** [Run the typing verifications](https://github.com/nion-software/nionswift/wiki/Developer-Installation#running-type-checks).

### Programming Background Material

If you're doing more advanced work, you'll need to understand the architecture of Nion Swift. If you're entry level or intern, we'll help you out!

Some of the Wiki pages are out of date; they're still useful to understand the background.

<!-- 1. Watch the Nion Swift introductory video (not done yet!). -->
1. Read the [Requirements](Requirements), [Functional Overview](Functional-overview), [Design Guidelines](Design-guidelines), and [Contributing](Contributing) documents.
1. Read the [NionUI documentation](https://nionui.readthedocs.io/en/latest/index.html), a UI framework based roughly on a Qt backend.
1. Read the [Debugging](Debugging) page for useful tips on debugging and development.
1. Read the Nion Swift background material on the Wiki
    * [Architecture](Architecture)
    * [Coordinate Systems](Coordinate-systems)
    * [Data Acquisition](Data-Acquisition)
    * [Data Items](Data-Items)
    * [Data Storage](Data-Storage)
    * [Data Structures](Data-Structures)
    * [Functional Overview](Functional-Overview)
    * [Line Plot Displays](Line-Plot-Display)
    * [Processing](Processing)
    * [Programming Interface](Programming-Interface)
1. Read the [NionSwift Instrumentation documentation](https://nionswift-instrumentation.readthedocs.io/en/latest/index.html).
1. Feedback is important! File issues for:
    * [incorrect documentation](https://github.com/nion-software/nionswift/issues)
    * [inconsistencies](https://github.com/nion-software/nionswift/issues) in User's Guide
    * [problems](https://github.com/nion-software/nionswift/issues) with installation
    * [bugs or problems or difficulties](https://github.com/nion-software/nionswift/issues) while using Nion Swift.

### Community Resources

1. Browse [open bugs](https://github.com/nion-software/nionswift/issues?q=is%3Aissue+is%3Aopen+label%3A%22type+-+bug%22), [feature requests](https://github.com/nion-software/nionswift/issues?q=is%3Aissue+is%3Aopen+label%3A%22type+-+enhancement%22), and [project boards](https://github.com/nion-software/nionswift/projects).
1. Browse [discussion groups](https://github.com/nion-software/nionswift/discussions).
1. Browse the [mailing list](https://app.element.io/#/room/#nionswift:matrix.org). Consider joining.
1. Browse the [chat room](https://app.element.io/#/room/#nionswift:matrix.org). Consider participating.

### Actual Development

We strongly recommend test driven development. Here is how we use it: write a test to demonstrate a bug; fix bug; ensure test passes with fix and fails without fix. For new features, write tests to test new feature after it has been added.

1. Sign the license agreement or make another arrangement with Nion for contributions.
1. Install private keys or credentials if working on private repositories.
1. Pick an issue or two in collaboration with your mentor or manager.
1. Ask questions about issue, plan for implementation, etc.
1. Write a test demonstrating the bug or testing the new feature.
1. Attempt to fix the issue and submit a PR. Submitting a PR will also run integration tests and type checking also.
1. Listen to feedback and revise until PR is accepted or postponed.
1. File additional issues or add explanation if not able to solve problem in existing code base.
1. Weekly checkin to review work and plan next steps.

## Typical Development Workflow

1. Pick a task/issue suited for your skill level and expertise based on priorities and suggestions from the team.
1. Spend some time discussing with the team and understanding the task in detail.
1. Why is the task required now? What are the benefits to users? What are the roadblocks? What are the prerequisite tasks?
1. Can the task be broken into smaller steps? Can the task be split into steps that are useful for other tasks? If so, do those first.
1. As much as possible, record plans/answers in the issue in GitHub.
1. Make a detailed plan for implementation (use a short [tasklist](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-tasklists) in GitHub) or email to the team.
1. Once the plan is approved by the team, begin implementing the solution.
1. Typically, starting implementation will expose additional issues - so repeat earlier steps as required.
1. Create a pull request for significant steps along the way. Review. Modify. Merge.

## References

- [Starter Issue List (Private)](https://github.com/orgs/nion-software/projects/22/views/1)
- [Ultimate Guide to Onboarding New Developers](https://codesubmit.io/blog/guide-to-onboarding-developers/)
