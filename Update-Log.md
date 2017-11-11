# UPDATE LOG

**Bug.** After logging out, logging in again triggers a j_security_check that prohibits the user from successfully navigating to the dashboard.

10.20.2017: Revised logout.jsp. Changed 
    response.sendRedirect("login.html");     to     response.sendRedirect("/");
This reroutes the application to the homepage instead of the login template, allowing the application to correctly route the user to the dashboard instead of a non-existent page.

**Bug.** When logging in, a 404 error is sometimes thrown on "favicon.ico".

10.20.2017: I copied the application's .png format icon and converted it to a 16x16 .ico file. I dropped this in the root directory of the application, src/main/webapp/. It seems that the application is searching for this file even though we've already pointed it to its .png icon, so it was expected that this would fix the issue. Now, however, while a 404 error is not thrown, the entire application redirects to localhost:8080/favicon.ico (in the development environment).

10.24.2017: A restart of the virtual machine appears to have fixed the issue. I can no longer replcate it. The favicon.ico remains in the site's root directory, as it appears to have fixed the issue, even though it never seems to get used.

**Bug.** When a Music course is updated, its department changes to Museum Studies. (Issue #1)

10.26.2017: This issue was caused because the department abbreviations for Music and Museum Studies are stored as MUS and MUST, respectively. The AngularJS filter used to obtain the correct department only required that the key prefix MUS match, and so returned MUST as well.

From the issue tracker: In `proposal.js`, the default department is set with the line

`$scope.selectedDept = $filter("filter")($scope.depts, { abbrev : $scope.proposal.newCourse.dept})[0];`

which by default searches any string that matches "MUS" at the start. We can force the comparator to be more strict and only retrieve the items which match the department abbreviation exactly by changing this to

`$scope.selectedDept = $filter("filter")($scope.depts, { abbrev : $scope.proposal.newCourse.dept}, true)[0];`

After applying this fix, the error appears to have been fixed.

**Bug.** The course edit form is not properly populated with gen eds. (Issue #21)

10.31.2017: The issue manifests in `edit-proposal.html` where we have the line

`<div class="col-xs-6 btn-removable" ng-repeat="genEd in proposal.newCourse.gen_ed">{{genEd}}<div class="pull-right" aria-hidden="true" ng-click="removeGenEd(genEd)">&times;</div>`

which says to iterate over proposal.newCourse.gen_ed. So we check `proposal.js` for newCourse. The variable is found in the `initProposal` definition. Either newCourse.gen_ed is empty, or we can't properly iterate over it. The problem turns out to be both. The code calls

    if (course.gen_ed) {
        $scope.proposal.newCourse["gen_ed"] = course.gen_ed.slice();
    } else {
        $scope.proposal.newCourse["gen_ed"] = [];
    }

but course.gen_ed does not exist so `newCourse.gen_ed` is never populated. Rather, `course` has the property `gen_eds`, which is a comma separated string of all the gen eds `course` satisfies. Thus we need to modify this block of code to say

    if (course.gen_eds) {
        $scope.proposal.newCourse["gen_ed"] = course.gen_eds.split(',');
    } else {
        $scope.proposal.newCourse["gen_ed"] = [];
    }

and now the form populates properly because we are using (a) a real variable name and (b) converting our string to a list. This fixes the issue as it is listed in the issue tracker.

11.07.2017: Even though gen eds now properly populate the edit form, it appears that they still do not appear on the course information page. It would be desirable to fix this issue across the board. We considered modifying the database to store all of the gen ed information as arrays and not strings; this is not feasible when such a simple fix as split exists. So we considered calling split every time a specific course is retrieved from the database. This is done in the `addToRecentlyViewed` function in `dataSrv.js`. However, we find that this does not fix the issue on the course information page, so we moved split back to `proposal.js`. In the process, we found a new bug: upon refresh, the course information page breaks. Instead of displaying course information, it displays the contents of the template `course-information.html`.