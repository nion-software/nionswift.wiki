# Labels used for issues

This project utilizes labels to categorize workflow, type, priority, difficulty, platform, and topics.

## Workflow

The workflow starts with **Backlog** to indicate it has been seen but not evaluated. Next it goes to **Planning** where the specific details of how it should appear in the application are worked out. After **Planning** it goes to **Ready** which means it is ready to be implemented. After **Ready** is **Working** which means an implementation is in progress. Following **InProgress** comes **Review** where the implementation is tested, and finally **Complete**. Issues may go forward and backward in the workflow.

* backlog
* planning
* ready
* inprogress
* review
* complete

## Type

The type is either **Bug** to indicate a problem with an existing feature or **Enhancement** to request a new or improved feature.

* bug
* enhancement

## Priority

The priority is **Critical** for issues that need an immediate fix, such as those causing data loss or significant usability problems. The priorities **High**, **Medium**, and **Low** can be used to represent the priority of issues at any time. The priorities will change throughout the life of the project.

* critical
* high
* medium
* low

## Difficulty

The label **Easy** is used to indicate an issue that can be addressed by a novice contributor. The label **Difficult** is used to indicate that this probably needs to be addressed by the core team. No label or **Normal** indicates a regular issue.

* easy
* normal
* difficult

## Platform

The labels **Windows**, **MacOS**, and **Linux** can be used to indicate an issue the applies only to a specific platform. No label indicates it applies to all platforms.

* windows
* macos
* linux

## Topics

The project involves many sections of code. The topics labels allow you to indicate an issue has to do with a specific section.

* line-plot
* raster-image
* workspace
* etc.

## Resolutions

When bugs are closed, a label is applied to indicate why they were closed.

* duplicate
* invalid
* wontfix
* resolved
* notreproducible
