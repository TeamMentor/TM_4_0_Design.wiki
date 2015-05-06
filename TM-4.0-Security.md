#### Security related Issues

This list contains the mapping of the know security issues that we are aware of on TM 4.0, namely:
 
* what we're working on (and want to fix before release)
* the ones we have accepted its risk 
* the ones that have been fixed 

##### Under review:
* GraphDB randomly fails. [#191](https://github.com/TeamMentor/TM_4_0_Design/issues/191)

##### To fix / to do:
 * Due to NodeJs Express static mapper, TM Design allows download of static files [#206](https://github.com/TeamMentor/TM_4_0_Design/issues/206)
 * Express Session is using a weak and shared secret [#209](https://github.com/TeamMentor/TM_4_0_Design/issues/209)
 * Express is running under debug mode [#239](https://github.com/TeamMentor/TM_4_0_Design/issues/239)
 * Run node websites in SSL [#147](https://github.com/TeamMentor/TM_4_0_Design/issues/147) 
 * No security headers [#208](https://github.com/TeamMentor/TM_4_0_Design/issues/208)
 * Write XSS fuzzing tests for forms used in 4.0 [#210](https://github.com/TeamMentor/TM_4_0_Design/issues/210) 
 * Create a Threat Model for TM 4.0 (Jade, Flare and GraphDB) [#269](https://github.com/TeamMentor/TM_4_0_Design/issues/269)
 * Map out current security practices with 'Simplified Implementation of the Microsoft SDL [#270](https://github.com/TeamMentor/TM_4_0_Design/issues/270) 
 * Create a visual map of all dependencies dependencies and review their security status [#275](https://github.com/TeamMentor/TM_4_0_Design/issues/275)
 * Change node dependencies from latest to specific versions [#276](https://github.com/TeamMentor/TM_4_0_Design/issues/276)
 * Add Authorization layer to TM_Graph [#291](https://github.com/TeamMentor/TM_4_0_Design/issues/291)
 * Add Authentication layer to GraphDB [#290](https://github.com/TeamMentor/TM_4_0_Design/issues/290)
 * Review TM Design 'REST proxying' of requests to TM Graph, and check for URL Path manipulations [#325](https://github.com/TeamMentor/TM_4_0_Design/issues/325)
 * Create an input validator for TMDesign URLs [#364](https://github.com/TeamMentor/TM_4_0_Design/issues/364)
 * Remove hard-coded account details from TM_Design [#368](https://github.com/TeamMentor/TM_4_0_Design/issues/368)
 * Add capability to programatically extract the parms used by exposed URLs [#369](https://github.com/TeamMentor/TM_4_0_Design/issues/369)
 * Add a global parameter filter to TM_Design, with a first implementation of MaxSize [#370](https://github.com/TeamMentor/TM_4_0_Design/issues/370)
 * Edit Add Unit Test to confirm that there are no raw-html outputs inside all Jade Pages [#385](https://github.com/TeamMentor/TM_4_0_Design/issues/385)
 * Do a security review/test on markdown engines and pick a safe one [#386](https://github.com/TeamMentor/TM_4_0_Design/issues/386)

##### Accepted (no fix):
 * No protection for CSRF [#207](https://github.com/TeamMentor/TM_4_0_Design/issues/207)
 * Html Articles can contain XSS exploits [#211](https://github.com/TeamMentor/TM_4_0_Design/issues/211)
 * It is possible to brute force TM Usernames and Passwords [#308](https://github.com/TeamMentor/TM_4_0_Design/issues/308)

##### Fixed:
 * NodeTM should connect to TM 3.5 backend over SSL and authenticate itself through ether SSO or session cookie [#90](https://github.com/TeamMentor/TM_4_0_Design/issues/90)
 * Support storage of auto tokens in local config file [#178](https://github.com/TeamMentor/TM_4_0_Design/issues/178)
 * Vulnerable to directory traversal [#335](https://github.com/TeamMentor/TM_4_0_Design/issues/335)
 * Seaching for HTML tags causes large number of results, it's slow and causes DoS [#753](https://github.com/TeamMentor/TM_4_0_Design/issues/753)

####TM Attack surface

See the test [routes.test.coffee](https://github.com/TeamMentor/TM_4_0_Design/blob/master/test/routes/routes.test.coffee#L3-L48) for the full mapping of all actions possible (i.e. the attack surface)

####Reporting a security vulnerability in TM 4.0

If you find a security issue with TM 4.0 please report it to us (using dinis.cruz@securityinnovation.com). 

If you want to have a go at find issues in TM 4.0 see [Please hack TeamMentor 3.4.1 (learn, maybe be paid or even get a job)](http://blog.diniscruz.com/2014/05/please-hack-teammentor-341-learn-maybe.html) for some details of what we have in the past (we will try to something similar one TM 4.0 is closer to release)