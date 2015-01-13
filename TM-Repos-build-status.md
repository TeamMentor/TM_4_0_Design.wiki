This page contains the badges for the main TM 4.0 repos

#### [TM_4_0_Design][design-url]

Design files (no data, just design)

| MASTER | DEV     | Lucy | Michael | Salle |
|--------|---------|------|---------|-------|
| [![Build Status][design-travis-img]][design-travis-url]   |   [![Build Status][dev-design-travis-img]][design-travis-url]  |  [![Build Status][lucy-design-travis-img]][design-travis-url]  |  [![Build Status][michael-design-travis-img]][michael-design-travis-url]  | [![Build Status][salle-design-travis-img]][salle-design-travis-url]  |

Code Coverage (Master): [![Coverage Status][design-coveralls-img]][design-coveralls-url]  
####[TM_4_0_GraphDB][graph-url] 

GraphDB that powers the ui (data, no design)

[![Build Status][graph-travis-img]][graph-travis-url] [![Coverage Status][graph-coveralls-img]][graph-coveralls-url]

####[node-teammentor][tm-url] 

Shared libraries shared by both Design and GraphDB, including API to access the 3.5 TM backend webservices

[![Build Status][tm-travis-img]][tm-travis-url] [![Coverage Status][tm-coveralls-img]][tm-coveralls-url]


### [TM_4_0_QA][qa-url]

QA/Integration tests for 4.0 UI. Note that for this **TM_4_0_QA** repo, travis is currently configured to also run **TM_4_0_Design** and **TM_4_0_GraphDB** tests, which will break the build [if some tests fail](https://github.com/TeamMentor/TM_4_0_Design/issues/190#issue-53312383).

[![Build Status][qa-travis-img]][qa-travis-url]


[design-url]:https://github.com/TeamMentor/TM_4_0_Design
[design-travis-img]: https://travis-ci.org/TeamMentor/TM_4_0_Design.svg?branch=master
[design-travis-url]: https://travis-ci.org/TeamMentor/TM_4_0_Design
[design-coveralls-img]: https://coveralls.io/repos/TeamMentor/TM_4_0_Design/badge.png?branch=master
[design-coveralls-url]: https://coveralls.io/r/TeamMentor/TM_4_0_Design?branch=master

[graph-url]:https://github.com/TeamMentor/TM_4_0_GraphDB
[graph-travis-img]: https://travis-ci.org/TeamMentor/TM_4_0_GraphDB.svg?branch=master
[graph-travis-url]: https://travis-ci.org/TeamMentor/TM_4_0_GraphDB
[graph-coveralls-img]: https://coveralls.io/repos/TeamMentor/TM_4_0_GraphDB/badge.png?branch=master
[graph-coveralls-url]: https://coveralls.io/r/TeamMentor/TM_4_0_GraphDB?branch=master

[tm-url]:https://github.com/TeamMentor/node-teammentor
[tm-travis-img]: https://travis-ci.org/TeamMentor/node-teammentor.svg?branch=master
[tm-travis-url]: https://travis-ci.org/TeamMentor/node-teammentor
[tm-coveralls-img]: https://coveralls.io/repos/TeamMentor/node-teammentor/badge.png?branch=master
[tm-coveralls-url]: https://coveralls.io/r/TeamMentor/node-teammentor?branch=master

[qa-url]:https://github.com/TeamMentor/TM_4_0_QA
[qa-travis-img]: https://travis-ci.org/TeamMentor/TM_4_0_QA.svg?branch=master
[qa-travis-url]: https://travis-ci.org/TeamMentor/TM_4_0_QA


[dev-design-travis-img]: https://api.travis-ci.org/TeamMentor/TM_4_0_Design.svg?branch=Dev
[lucy-design-travis-img]: https://api.travis-ci.org/TeamMentor/TM_4_0_Design.svg?branch=Dev

[michael-design-travis-img]: https://api.travis-ci.org/michaelhidalgo/TM_4_0_Design.svg
[michael-design-travis-url]: https://travis-ci.org/michaelhidalgo/TM_4_0_Design
[salle-design-travis-img]: https://api.travis-ci.org/tekgirl77/TM_4_0_Design.svg
[salle-design-travis-url]: https://travis-ci.org/tekgirl77/TM_4_0_Design

