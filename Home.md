Welcome to the Infinite Orbits Flight SW knowledge base !!!


# Flight SW knowledge base


## What is this ?

The Flight SW knowledge base is the place where all processes, how-tos, and tool configuration to build the Infinite Orbits flight SW is going to be stored and maintained.

Any member of the Flight SW team can refer to this knowledge base to learn how to proceed for every flight SW related activity. Contribution to improvements is also welcome.

## A temporary solution

The current solution is to use a GitHub based wiki. While this allows for a quick start, and working with minimum tooling, it may be too simplistic for medium term future needs. But, the company might be switching to more complete knowledge base tools like e.g. `Confluence`. When the company switches to a more comprehensive tool, having started with GitHub will allow easy conversion.

## Baseline and Working Repository

The knowledge base is made of two distinct parts:

- The **baseline** is a read-only content that present the actual applicable set of processes, rules and how-to.
  It is accessible through [this wiki page](https://github.com/stef-infinite-orbits/test-wiki/wiki/Home).
- The **working repository** is a GitHub project which anyone can clone on its own PC. This allows:
  - Local access to the processes.
  - Local update of the processes in order to propose an improvement. When pushing the modified processes (aka "the proposal"), the **process owner** will be prompt to review the proposal, and if accepted, the process owner will merge it to the next working repository version, and to the baseline, at the appropriate time.

The current process owner is: **Stéphane Millet**.

![ProcessConfiguration](https://github.com/stef-infinite-orbits/test-wiki/assets/162996849/0519d67d-8fb0-4986-bc05-cc9754dbfac8)

## Structure of the knowledge base

The knowledge base is structured in the following way:

````
root/
  + index.md        (this file)
  + images/        (a folder where to store global images)
  + topic1_Folder  (a folder where to store a topic files)
  + topic2_Folder  (etc...)
````

Each topic folder shall be structured in the following way:

````
Topic_Folder/
  + index.md       (the topic file)
  + images/        (a folder where to store topic images)
  + other files or folders to be referenced by index.md
````


# Topics

- [Code documentation](https://github.com/stef-infinite-orbits/test-wiki/wiki/Code-Documentation)
- [Coding Rules](https://github.com/stef-infinite-orbits/test-wiki/wiki/Coding-Rules)