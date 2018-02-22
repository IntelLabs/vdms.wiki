Contributions are more than welcome, and greatly appreciated.

We expect any contributions to be done through Pull-Requests.
We also appreciated comments and issues through the Issues tracker.

## General Code Conventions

* No trailing whitespace; no trailing empty lines
* No TABs
* Indent set at four spaces

### C++ Specific

* “private:” and “public:” tags aligned with “class” keyword
* Class name start with a capital letter
* Filename all lowercase and using dash as word separator
* Header file use “#pragma once”
* Private members start with an underscore (“_”) prefix
* Keep your lines to about 80 characters or less in length
* No copy-and-paste from an open source projects. Clean code is an important requirement. If inserting code taken from other source, specify licenses together with the pull request, and we will evaluate if there is not conflicts.
* When there is something not covered in these instructions, we follow [this guide](https://google.github.io/styleguide/cppguide.html)

## Workflow Conventions

We follow [this workflow model](http://nvie.com/posts/a-successful-git-branching-model/).

* Develop/debug on a branch, started at "develop" (e.g., git checkout develop; git checkout –b <NEW-FEATURE>).

* Prefer smaller, independent commits (make them ideally suited for “cherry-picking”)

    * First line of commit message descriptive of the commit; end with a period (‘.’)
    * One empty line, if more detailed explanations are needed
    * More detailed explanations in as many additional lines as needed
    * Use present tense and active voice (“Fix bug #8848” and not “Bug #8848 fixed” or “Fixed bug #8848”)
    * Keep your lines in the commit message to about 80 characters or less in length

* When ready, create a pull request against the "develop" branch.


## Tests

After you are ready for commit, run the tests.
Tests are run from the tests folder, we use gtest.
Make sure all the tests passes, if not, please fix the code, or the failing tests, or contact the person who wrote the test for help.
Make sure that when running the tests, nothing else is printed on the screen other than gtest information.
After running, all you should see on screen is something like:

    user@machine:~/vcs/vdms/tests$ sh run_tests.sh

    [==========] Running 10 tests from 2 test cases.
    [----------] Global test environment set-up.
    [----------] 9 tests from PMGDQueryHandler
    [ RUN      ] PMGDQueryHandler.addTest
    [       OK ] PMGDQueryHandler.addTest (6 ms)
    [ RUN      ] PMGDQueryHandler.queryTestList
    [       OK ] PMGDQueryHandler.queryTestList (0 ms)
    [ RUN      ] PMGDQueryHandler.queryTestAverage
    [       OK ] PMGDQueryHandler.queryTestAverage (1 ms)
    [ RUN      ] PMGDQueryHandler.queryTestUnique
    [       OK ] PMGDQueryHandler.queryTestUnique (0 ms)
    [ RUN      ] PMGDQueryHandler.queryNeighborTestList
    [       OK ] PMGDQueryHandler.queryNeighborTestList (1 ms)
    [ RUN      ] PMGDQueryHandler.queryConditionalNeighborTestList
    [       OK ] PMGDQueryHandler.queryConditionalNeighborTestList (0 ms)
    [ RUN      ] PMGDQueryHandler.queryNeighborTestSum
    [       OK ] PMGDQueryHandler.queryNeighborTestSum (0 ms)
    [ RUN      ] PMGDQueryHandler.addConstrainedTest
    [       OK ] PMGDQueryHandler.addConstrainedTest (1 ms)
    [ RUN      ] PMGDQueryHandler.queryNeighborLinksTestList
    [       OK ] PMGDQueryHandler.queryNeighborLinksTestList (0 ms)
    [----------] 9 tests from PMGDQueryHandler (9 ms total)

    [----------] 1 test from QueryHandler
    [ RUN      ] QueryHandler.addTest
    [       OK ] QueryHandler.addTest (7 ms)
    [----------] 1 test from QueryHandler (7 ms total)

    [----------] Global test environment tear-down
    [==========] 10 tests from 2 test cases ran. (16 ms total)
    [  PASSED  ] 10 tests.
