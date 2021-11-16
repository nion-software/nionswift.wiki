Here are some guidelines if you are already working on user documentation or want to contribute.

## Documentation Scope

Nion Swift is a data visualization and processing application with data acquisition capabilities.

Documentation of instrument/microscope specific operations and some camera/acquisition related operations will not fit cleanly into the core user documentation and should instead be included with the instrumentation kit or more specific instrument related projects.

User documentation should apply to the current code in GitHub. We try to make minor releases every 4-8 weeks, so accepted changes will be published frequently.

If you are documenting a feature being developed on a branch or disabled by a feature flag, consider writing the documentation on a branch.

Documentation is needed for general description, installation, use, and scripting.

## General Note

Please [file issues](https://github.com/nion-software/nionswift/issues) for incomplete, inconsistent, difficult to understand, or out of date information for any of these steps. Feedback is important.

## Getting Ready to Contribute

1. Browse the [Nion website](https://nion.com/) to understand Nion's electron microscope product.
1. Understand the purpose of Nion Swift and read the [User's Guide](https://nionswift.readthedocs.io/en/latest/index.html) (incomplete, but useful).
1. Install Nion Swift and try to do some simple tasks (this is easier said than done; and this is where we will need some improved documentation!). You can download a drag-and-drop version of [Nion Swift 0.16.0 for macOS](https://nion.com/swift/files/NionSwift-0.16.0.dmg), an installer of [Nion Swift 0.16.0 for Windows](https://nion.com/swift/files/NionSwift-0.16.0.msi), or you can follow the (more complicated) [installation instructions]((https://nionswift.readthedocs.io/en/latest/installation.html#installation)) on macOS, Windows, or Linux.
1. Meet the development team via email or zoom, trade contact information (email, chat, zoom, optionally phone).
1. Review expectations and state of the product with your mentor or manager.
<!-- Take a virtual tour of the Nion office (not yet available!). -->

## Where does the User Documentation Live?

The user documentation currently lives [alongside the source code in GitHub](https://github.com/nion-software/nionswift/tree/master/docs). It is written in [RestructuredText markup](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html), processed automatically when updated on GitHub, and published to the [readthedocs website](https://nionswift.readthedocs.io/en/latest/index.html).

## What Can You Do?

The existing documentation is minimal, so there are many ways to contribute!

As a rough guide, this is how we expect user documentation to evolve over time.

0. Little or no documentation (where we are today)
1. Basic text explanation of capabilities
2. Add how-to guides within appropriate sections for common use cases
3. Add screenshots (for stable features first)
4. Add video tutorials (for extremely stable features)
5. Translate documentation to other languages

The easiest way to contribute is to [file issues](https://github.com/nion-software/nionswift/issues) for anything you find confusing or wrong, particularly when you start the software or when using a new feature. There are many missing pieces, so don't go overboard.

You can also write documentation. We recommend starting small and basic and then expanding as your skills grow.

Ideally you can configure the documentation build and run it locally on your own computer and then submit a pull request via GitHub. This allows us to review the submission, make comments, and merge it with less work and it much preferred.

However, at this early stage, we are also happy to take submissions as un-styled (plain) text files and not include any styling. The best way is to follow the guidelines for [RestructuredText markup](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html).

Another alternative would be to write your text on a personal Wiki page such as that provided by GitHub and then we can copy from the Wiki page.

If you are including images (not recommended at this stage), please use a pull request.

Please do NOT submit Word documents or any other formatted text such as RTF, PDF, or Latex.

## Documentation Styles

Documentation should be written in standard English with proper spelling and punctuation. If you find documentation which does not adhere to this standard, please file an issue or submit a pull request with the change.

As a quick stand-in for Nion Swift specific styles, the Blender [style guide](https://docs.blender.org/manual/en/latest/about/contribute/guides/writing_guide.html) and [markup guide](https://docs.blender.org/manual/en/latest/about/contribute/guides/markup_guide.html) are useful starting points.

## Configuring the Documentation Build

Nion Swift uses [Sphinx](https://www.sphinx-doc.org/en/master/), a Python documentation generator, to produce documentation. The basic idea is that you will write documentation using Markdown syntax in text files and generate HTML files from the Markdown files. Nion Swift already is configured to automatically publish the resulting HTML files on the [Nion Swift documentation site](https://nionswift.readthedocs.io/en/latest/index.html), hosted by [readthedocs.org](https://readthedocs.org/).

To configure the documentation build, you will first need to [create a GitHub account](https://github.com/).

Next you will need to [download the GitHub Desktop application](https://desktop.github.com/), launch it, and sign into your GitHub account. We suggest reading the documentation for GitHub Desktop. Git and GitHub are complex tools, so expect a learning curve.

Next, you will "Clone a Repository from the Internet...". Any easy way to do this is to visit the [Nion Swift GitHub page](https://github.com/nion-software/nionswift) and click on the green **Code** button and select "Open with GitHub Desktop". This will return you to GitHub desktop where you can specify a directory into which the project will be placed.

At this point, you have a copy of Nion Swift on your local machine. The basic workflow now is to modify the documentation files, render them to HTML on your local machine, and then do a "pull request" to the main project on GitHub when you are ready to submit your changes. A "pull request" is a request for the Nion Swift maintainers to review your documentation, give feedback, and ultimately merge your changes into the main project.

Next, you will have to install a new copy of Python 3.9 on your machine. Your machine may already contain a version of Python; however, we recommend installing a new copy using the [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html), so that you get the latest version and easily add additional packages without affecting the pre-installed Python in your operating system. We recommend using default/recommended values for any settings in the installer.

Once Python is installed you will need to launch a command line tool. On macOS and Linux, this is called **Terminal**. On Windows, you will use **Command Prompt**. Once you have launched the command line tool, you will need to enable the Python environment (aka the "conda environment").

(INCOMPLETE INSTRUCTIONS; WORK IN PROGRESS)

<!-- TODO: Image styles. Mac preferred. Describe scaling requirements. -->

<!-- TODO: Header styles. What are the valid header levels? -->

<!-- TODO: How to denote menu items and key accelerators? Use Control/Command for Win-Linux/macOS. -->
