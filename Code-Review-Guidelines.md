Please note that just because a pull request is submitted to the `jira-journal` repository doesn't mean we will accept your contribution to the core.

## Before Submitting a Pull Request
First, please do a thorrough review of your own changeset. To improve the chances to get a pull request merged you should ensure following:
 
* [ ] Does my code compile without errors and run without exceptions in happy path conditions?
* [ ] Have I checked this code to see it triggers compiler or static analysis warnings?
* [ ] Have I covered this code with appropriate tests, and are those tests currently green?
* [ ] Have I run our performance/load/smoke tests to make sure nothing I've introduced is a performance killer?
* [ ] Have I run our suite of security tests/checks to make sure I'm not opening vulnerabilities?

## Reviewing a Pull Request
* [ ] Does this code read like prose?
* [ ] Do the methods do what the name of the method claims that they'll do? Same for classes?
* [ ] Can I get an understanding of the desired behavior just by quick scan through unit and acceptance testing?
* [ ] Does the understanding of the desired behavior match the requirements/stories for this work?
* [ ] Is this code introducing any new dependencies between classes/components/modules and, if so, is it necessary to do it?
* [ ] Is this code idiomatic, taking full advantage of the language, framework, and tools that we use?
* [ ] Is anything here a re-implementation of existing functionality the developer may not be aware of?
