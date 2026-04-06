# # ## ### # ## ### Welcome to the wecook-events wiki!

Feb 5th:
* yuyang31 1. nothing yet 2. to analyze the user stories 3. nothing yet.
* huihao:1. nothing yet 2. do the product backlog #9-#16 3. nothing yet. 
* Liam:1. nothing yet 2. do 8 user story  3. nothing yet.
* Jiawang:1. nothing yet 2. Analyze 8/48 user stories 3. nothing yet.
* Will: 1. nothing yet; 2. Analyze 8/48 user stories; 3. nothing yet.
* tianxu3 : 1. nothing yet; 2. Analyze 8/48 user stories; 3. nothing yet;

Feb 12th:
* huihao:1.briefly analyzing the User stories #9-#16 2.Fully analyzing User stories #9-#16 and convert stories into part 2 deliverable format 3.had three midterms this week.

* Will: 1. Analyzed the User stories #1-#8 2. Considering converting these 8 stories into fully functional sections 3. a quiz; an assignment deadline; and a midterm this week.

* Liam: 1.Analyzing the suer stories #41-#48 2. organize other user stories  3. having 4 midterms

* Jiawang: 1. Analyzing the User stories #17-#24 2. Translate analyzed User stores into GitHub issues, and try to design the UI based on issues. 3. Doing assignments and reviewing quzzies.

* yuyang31: 1. Analyzing the user stories #25-32 2. Throw issues based on these stories. 3. Review contents of all my courses and do assignments.

* tianxu3: 1.Analyzing the user stories #33-40 2. 2. Convert User stories #33-40 into detailed deliverable format and create GitHub issues. 3.a quiz; an assignment ddl;

Feb 26th:
* Will: 1. Analyzed the User stories #1-#8 by opening issues with detailed acceptance criteria and tags 2. Designed log-in UI for organizers 3. Finished a midterm of a CS course 

* tianxu3: 1.Analyzed the User stories #33-38  2.Designed CRC cards for 4 classes  3.2 assignments ddl 

* jiawang3: 1.Analyzed the User stores #17-24 2.Finished and uploaded CRC cards. 3. Assignments and quzzies

* Liam : 1. Analyzed the User stories #41-#48 2. Designed User interface UI 3. Finished some midterms for CS course

* huihao:1.Design UI interface(organizer part) 2.analyze project part 3  3.Assignment from other courses 

* yuyang31: 1. Analyzed the rest User stories 2. Disigned User Interface UI 3. nothing

March 5th:
* Huihao: 1. Divide the Part 3 tasks and complete the assigned ones  
          2. Provide skeleton base code for the user classes  
          3. Wait for a concrete plan for Project Part 3  

* tianxu3: 1.divide part 3 tasks and complete the allocated tasks
           2.Design the lottery methodology for organizer + the applicant replacement mechanism + the image delete
           3.Waiting for the pull request for AdministratorActivity part for image deletion

* jiawang3: 
1. Divide part 3 tasks and finish the allocated tasks
2. Design the Administrator Management Feature and the UI navigation logic for Admin
3. Need completed User and Event classes for querying elements in the database

* yuyang31:
1. Divide part 3 tasks and finish the allocated tasks.
2. Design the user event feature and the navigation logic for user.
3. Waiging for a nice data structure design.


March 12:  
* Huihao: 1. Finished part 3  
          2. Planned for project part 4  
          3. Sometimes had to wait for pull requests from earlier parts to be merged first  

* Will: 1. mainly acted as the integrator for Will-Halfway-Checkpoint, pulling together work from multiple teammates and keeping the branch in sync with main. Through those merges, I helped land major features including the QR deep-link event entry flow, mandatory waitlist geolocation with organizer registration map support, and broader organizer/user event flow improvements. The branch now contains substantial updates across core activities, manifest and model adjustments, and expanded instrumentation test coverage, plus added admin-related reference files in doc/. 

2. Be proceeding with part 4 and setting pre-automation using Github Actions for safer and more efficient dev workflow. 

3. I focused on stabilizing broken organizer flows and cleaning up edit/create event behavior. I fixed flaky Espresso tests by replacing typeText with replaceText (to avoid TextWatcher/input issues), increasing wait times for slow screen transitions and Firestore writes, and consolidating edit-event checks into OrganizerFlowTest; this specifically addressed failures in bottom-nav switching, notification screen reachability, and event creation flow tests. I also improved test robustness by adding explicit timeout assertions and lifecycle-state checks, added safer null-handling in OrganizerCreateEventActivity, fixed back-navigation handling in OrganizerEditEventActivity so cancel/exit behavior is consistent, and updated the Event model with missing poster/QR path getters and setters. On top of that, I added Firebase Storage dependency support and introduced an admin menu resource, which supports the broader admin-related changes merged through that PR.

* yuyang31
1. Finishing allocated features. Adding javadocs.
2. Planning for project part 4 
3. Dealed with pull requests conflicts.

* Liam
1. Finishing remaining user features and optimize UI.
2. Preparing part 4
3. Conflicts with other features and test issues

* jiawang3
1. Finished administrator browsing & deleting features.
2. Start working on part 4.
3. Waiting for other user features to be implemented.

* tianxu3
1. Complete allocated features, including lottery and replacement draw
2. Start working on part 4
3. Solve the conflict on local branch to the main branch

March 19:
* Will
1. Tried to set up an automatic workflow for instrumented tests, but failed; started working on part 4
2. Working on the issues #97, #98, #99
3. No hurdles at that time

* Huihao
1. Starting working on part 4
2. Try solving timezone issues, add input validation according to feedback
3. Waiting for feedbacks

* tianxu3
1. Start working on part 4
2. Work on lottery notify
3. No issues yet

* jiawang3
1. Start working on part 4
2. Try to finish all Admin features
3. Nothing yet

* Liam
1. Start working on part 4
2. Try to finish notification
3. Nothing

* yuyang31
1. Planning to assign myself US 01.04.02, 01.01.03, 01.05.06, 01.08.01
2. Working on fixing previous features based on the feedback.
3. Nothing

March 26
* Will
1. Finished issues #97, #98, and #99; reviewed a PR from the member and approved it
2. Continue wrapping up the remaining issues
3. No hurdles so far

* Huihao
1. Applied some validation check for waitlist registration date and reworked the date format
2. Plan to work on issue #102, #106
3. No hurdles so far

* yuyang31
1. Applied validation check on the registration period.
2. Plan to work on the assigned issues
3. No hurdles so far

* jiawang3
1. All Admin features implemented, except new user stories for Admin.
2. Implement US 03.09.01 and US 03.10.01.
3. Nothing

* Liam
1. Notification Part
2. Not check notification bugs
3. nothing

* tianxu3
1. Check and change the part for selectedlist
2. Filter setting part
3. nothing

April 2
* Will
1. Finished issues #23 and enhanced the issue #33
2. Working on issues #92 and #5
3. No hurdles so far

* jiawang3
1. All Admin US implemented.
2. Fix some interaction and deletion logic for Admin.
3. Nothing

* tianxu3
1. Did some part of Filter for search(tho not executed)
2. Implement the Notifying to entrant after reselected by lottery draw and the export of final selectlist to csv format
3. Nothing