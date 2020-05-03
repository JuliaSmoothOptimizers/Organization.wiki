<img src="https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png" alt="Git logo" width="200">

<p>&nbsp;</p>

* [Official site](https://git-scm.com)
* [Video tutorials](https://git-scm.com/videos)
* [Interactive tutorial on branching](https://learngitbranching.js.org)
* [Handbook](https://guides.github.com/introduction/git-handbook)
* [Cheat Sheet](https://www.git-tower.com/blog/git-cheat-sheet)
* [Cheat Sheets in other languages](https://services.github.com/on-demand/resources/cheatsheets)
* [Pro Git](https://git-scm.com/book/en/v2) (reference book)
* [Git Flow](https://nvie.com/posts/a-successful-git-branching-model) an elaborate Git workflow

# A Few Words on Pull Requests

First of all, we would be delighted to review your pull requests!

There are many resources out there on how to write good/effective pull requests.
For example: [How to Write the Perfect Pull Request](https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request).

In addition to general guidelines, **please, please, please, keep each pull request focused on a single set of related changes**.
It is perfectly fine to send several pull requests if you intend to propose several changes to a package.
However, it is important to keep each pull request laser-focused.
Because everyone is extremely busy, keeping your pull request as focused as possible ensures that we can review it in a reasonable time.

Any pull request should be accompanied by a clear description of its purpose and any context that will help us understand the reason why it is being submitted.

An effective pull requests either
* adds a new feature in the form of one or more new files and does not require changing other files in the package;
* modifies an existing feature by proposing changes related to that feature *only*;
* improves the documentation *only*;
* prepares for the addition of a new feature by modifying the existing structure of the package in a minimal way. The pull request does not yet contain the new feature but it is supported by a description of how the changes will accommodate the new feature.

If your pull request touches several unrelated parts of a package, we will ask you to split it up.

If a pull request fixes a bug, an efficient way to work towards a fix would be:
1. open a pull request that simply adds a test that reproduces the bug;
2. following failure of continuous integration and after discussion with the maintainers, open an issue to alert us of the bug;
3. if possible, add new commits to the pull request with the fix.

The above is not always possible.
For example, the bug could be intermittent or its source could be unknown.
In such a case, we would greatly appreciate if you would simply open an issue.

- TODO: pull requests that should report benchmarks
