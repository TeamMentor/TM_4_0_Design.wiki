##Github Issue Standard


####All issues must:

* Be actionable, written as an action form and represent or strive for a goal
* Related to code, configuration, content, or functionality (current/future) of TM
* Relate to actor interacting with TM (user, admin, developer, tester, editor, services user)
* Represent a unit(s) of work or research
* Close as soon as possible. They may be transitioned to another issue type and/or repository
* Reside as close as possible to code/content (in the repository where it resides)

#### Issue Types:

There are several issue types that will be used.

* **Bug** – Bugs in the code, configuration, documentation, reported from customer, tester, or developer (Label – Type: Bug)
* **Epic Story** – These are high level stories about what a product should do. These are aggregate of other stories used to plan milestones. These will only contain a github tasklist. Each item on the tasklist is a link to a Story (Label – Type: Epic)
* **Story** – Specific scenario (use case) that an actor should experience, written from the perspective of an actor. Ex. “As a/an admin/user/customer I should be able to navigate to an article based on a concept I am interested in”. A story may stand on its own or may be a tasklist where each item is a Feature or a Task. But it may not be a standalone and a tasklist at the same time. (Label – Type:Story)
* **Feature** – A new feature requested from customer, tester or developer, written from the perspective of the application. “Navigation button should open a list of indexes”. Feature should be tied to a Story. (Label – Type:Feature)
* **Task** – A scheduled task that needs to be done, m ay derive from feature request, bug, or a combination, or may stand on its own. Ex. “Archive and delete old github repositories” (Label – Type:Task)
* **Question** – A question or discussion item that may relate to a another particular issue, or stand on its own. It must relate to past, current or future versions of TM, vision of TM, content, or client. **Important** Each question item has a Time To Live. Initially set to 2 weeks. Every time there is activity TTL extends for another week. Once TTL is expired the question is closed and if appropriate, moved to another issue type and reworded accordingly. (Label – Type:Question)



### Priority Definitions

Each story/feature/task/or bug is prioritized as to below

#### Bug

* **P0**: Hot customer issue, fix needed within 48 hours, or application won’t launch. Service for one or more customers is completely down. Content is incorrect or otherwise requires immediate update
* **P1**: Important customer issue, fix needed within 1 week, major functionality is completely blocked/unusable, security or performance. Service for one or more customers is degraded. Content is misleading or new significant field developments require an update.
* **P2**: Major functionality is experiencing a non-blocking problem or minor functionality is completely blocked. Minor Service issues, customer configuration requests, usage questions. Content is outdated, sample code does not work, broken formatting, major language corrections.
* **P3**: Minor functionality is experiencing a non-blocking problem. Content links are broken, outdated references, missing internal links.
* **P4**: Fit and finish. Content typos, minor language corrections, spelling mistakes
Customer can mean internal or external customer.

#### Story/Feature

* **P0**: Blocking customer adoption
* **P1**: Important customer / PrM / request. Or strategic Vision.
* **P2**: Major functionality improvement
* **P3**: Minor functionality improvement
* **P4**: Fit and finish

#### Task
* **P0**: Critical for the release, would not ship without it
* **P1**: Important for the release, would hate to ship without it
* **P2**: Nice to have for the release
* **P3**: Needs to be done, but not needed for the release
* **P4**: Would be nice to have eventually

#### Question

* **P0**: Blocking all further work, need an immediate answer/decision
* **P1**: Blocking some work, need an answer soon
* **P2**: General discussion/question requiring a quorum consensus
* **P3**: General discussion, would be great to have an answer
* **P4**: General discussion would be nice to answer at some point