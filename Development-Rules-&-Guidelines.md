**R10** Documentation requirements for pull requests.  Each significant pull request must be preceded with accompanying documentation with a minimum of 3 days prior notice.  The reason is that developers introducing significant changes/improvements must allow a period of open and fair community debate around the feature prior to implementation.  How can you provide notice, 1) post a new [issue](https://github.com/spoofzu/DeepViolet/issues), 2) post to the [Google DeepViolet Group](https://groups.google.com/forum/#!forum/deepviolet-development).  Pull requests not accompanied with the documentation link OR have not waited at least 3-days will be rejected.

**R20** Nascent pull requests for stylistic changes.  Each person has different design and coding styles.  Consider the following example,
    if(condition) {
    .. do something..
    }
OR
    if(condition)
    {
    .. do something..
    }
Any pull requests based purely upon these coding style preferences will be rejected.  If you are submitting new code you are allowed to choose a style that works for you.  Anyone making changes to your code can adopt their own coding style.  However, developers are not allowed to reformat code in other areas just because they don't like others coding styles.  The reason these pull requests will be rejected is two part, 1) if your not contributing you don't get to dictate coding style preferences to others, 2) it significantly increases the time it takes to review pull requests and adds no value to the project.

**R30)** Ease of use is key.  Any improvements must not introduce needless complexity.

**R40)** Only check in a consistent set of changes. They don't have to fully implement new functionality, but they must not break existing functionality.

**R50)** Where possible basic unit tests should be included.

**R60)** Make sure that any 3rd party code and libraries you introduce is licensed in a compatible way with the Apache v2 license.  Message project leader with questions.

**R70)** If you copy code (having checked the license as above) you should always acknowledge the original author and if possible include a link to the original version

**R80)** Please create [Issues](https://github.com/spoofzu/DeepViolet/issues) for all significant changes and post messages to the [development group](https://groups.google.com/forum/#!forum/deepviolet-development) so that everyone knows whats going on.

**R90)** Check in code that is cleaner than you checked out, aka 'Clean Code' ([http://www.cleancoders.com/](http://www.cleancoders.com/))

_Development Rules & Guidelines adapted in part from those provided for the [OWASP ZAP project](https://github.com/zaproxy/zaproxy/wiki/DevGuidelines)._