If you are a Nion Swift user or developer, there are many ways to contribute to the project.

- File issues for bugs or feature requests
- Comment on existing issues with pertinent information
- Isolate problems with UI, features, or performance and write tests
- Contribute source code

If you are submitting an issue, please try to answer these common questions.

- What version of Swift are you running?
- How has Swift been installed?
- What is the underlying Python environment?
- What packages is Swift running?
- How can the issue be reproduced?
- What is the motivation behind the feature request?
- Can this be reproduced on a new minimal project file?

For performance issues.

- What are the specs of the machine (CPU/memory/storage-type)?
- Is there a particular action that seems particularly sluggish?
- Is it always sluggish (i.e. immediately after launch) or does it slowly get worse?

If you are contributing source code, please be aware of the following decision points.

- Can you implement your custom code using the Nion Swift public API? If so, this is the good way to have custom code that will be compatible with future versions.
- Does you custom code belong in Nion Swift or one of its extension packages? For instance, almost all acquisition related code would go into a specific extension such as `nionswift-instrumentation-kit` or even something more specific.
- Can you only implement your custom code using internal Nion Swift API? If so, this will be difficult to maintain over time. You should file issues requesting public API to be extended to accommodate your custom code.
- Does you custom code require internal access to Nion Swift and is it something that would appeal to a wide range of users? If so, you should get your code into a well documented state and create a pull request to have it integrated into the base project.
- Are you willing to agree to the licensing terms for contributions? User facing code is typically released on GPLv3 and library/processing code is typically released on Apache license. However, Nion reserves the right to make licensing changes to ensure the longer term survival of the project.

If you are submitting a pull request, you can expect the following.

- The Nion Swift code base has very specific code formatting and documentation requirements. At a minimum, your code should be well typed and pass `mypy` and `flake8` verification tools.
- The code base has purposely limited upstream requirements (e.g. numpy, scipy) and your code should typically not depend on any Python package not already included. This can be discussed on a case by case basis, but the bar is high for inclusion of a new dependency.
- Your code must pass existing regression tests on all supported platforms and configurations with minimal modifications to existing tests and must include reasonable test cases for its own new behavior.
- If your code is rejected, we may suggest expanding the public API so that your code can be accommodated as an extension package.
- Each commit should focus on one specific change and should not include extraneous formatting changes. Commit messages should follow the standard Git commit format (one line up to approx. 100 characters, followed by blank line, followed by explanation split into 100 character lines).
