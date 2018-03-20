# Luther Course Proposal Database Guide

This document details the design of the database, giving the fields in the collections, the type of the field, and a brief description of what each field contains.

## Collections

[Users (users)](#users)  
[Courses (proposals)](#courses)  
[Proposals (proposals)](#proposals)  
[Departments (depts)](#depts)  

### Users

<table>

<tbody>

<tr>

<th class="field">Field</th>

<th class="type">Type</th>

<th class="desc">Description</th>

</tr>

<tr class="odd">

<td class="field">name</td>

<td class="type">str</td>

<td class="desc">The first and last name of the user. This is automatically retrieved through login.</td>

</tr>

<tr>

<td class="field">email</td>

<td class="type">str</td>

<td class="desc">The '@luther.edu' email address of the user.</td>

</tr>

<tr class="odd">

<td class="field">dept</td>

<td class="type">list(str)</td>

<td class="desc">A list of departments of which the user is a member. These are stored as the abbrevieations detailed in the [depts](#depts) collection. This field can be modified by a user and is requested upon first login.</td>

</tr>

<tr>

<td class="field">division</td>

<td class="type">list(str)</td>

<td class="desc">A list of divisions that the user belongs. Most often, this will be a single division. This field is inferred from the [depts](#depts) collection.</td>

</tr>

<tr class="odd">

<td class="field">chairs</td>

<td class="type">list(str)</td>

<td class="desc">A list of the depts/ organizations of which the user is a chair of. This may be empty for most people. To become chair of a dept, an administrator must make the change.</td>

</tr>

<tr>

<td class="field">recentlyViewed</td>

<td class="type">list(obejct_ids)</td>

<td class="desc">A list contianing the object IDs of the last 10 courses or proposals a user has viewed.</td>

</tr>

</tbody>

</table>

[Top](#top)  

### Courses

<table>

<tbody>

<tr>

<th class="field">Field</th>

<th class="type">Type</th>

<th class="desc">Description</th>

</tr>

<tr class="odd">

<td class="field">title</td>

<td class="type">str</td>

<td class="desc">The title of the course.</td>

</tr>

<tr>

<td class="field">name</td>

<td class="type">str</td>

<td class="desc">The name of the course in the format of < dept > - < number >. For example: CS-150</td>

</tr>

<tr class="odd">

<td class="field">credit_hrs</td>

<td class="type">int</td>

<td class="desc">The credit hours for a given course. This correlates the minimum credit hours the registrar keeps track of.</td>

</tr>

<tr>

<td class="field">capacity</td>

<td class="type">int</td>

<td class="desc">Maximum number of students per-class.</td>

</tr>

<tr class="odd">

<td class="field">gen_ed</td>

<td class="type">list(str)</td>

<td class="desc">A list of all college requirements that the course can fufill. The complete list is as follows:

["BL", "SKL", "WEL", "REL", "NWL", "NWNL", "HB", "HBSSM", "HE", "HEPT", "INTCL", "HIST", "QUANT"]

</td>

</tr>

<tr>

<td class="field">desc</td>

<td class="type">str</td>

<td class="desc">The description of the course. This is taken initally from information from the registrar.</td>

</tr>

<tr class="odd">

<td class="field">dept</td>

<td class="type">str</td>

<td class="desc">The department the class is under. This corresponds to the subject field in the information from the registrar and should match the dept in the course name.</td>

</tr>

<tr>

<td class="field">division</td>

<td class="type">str</td>

<td class="desc">Inferred from dept. This is the division the class falls under.</td>

</tr>

</tbody>

</table>

[Top](#top)  

### Proposals

<table>

<tbody>

<tr>

<th class="field">Field</th>

<th class="type">Type</th>

<th class="desc">Description</th>

</tr>

<tr class="odd">

<td class="field">owner</td>

<td class="type">str</td>

<td class="desc">The name of the user who created the proposal.</td>

</tr>

<tr>

<td class="field">Stage</td>

<td class="type">int</td>

<td class="desc">A numeric value representing the stage of the proposal.

<table style="float:right;">

<tbody>

<tr style="background-color: pink;">

<td>0</td>

<td>Just created. Has not gone under any review</td>

</tr>

<tr>

<td>1</td>

<td>Under division review.</td>

</tr>

<tr style="background-color: pink;">

<td>2</td>

<td>Passed division review, up for review by APC.</td>

</tr>

<tr>

<td>3</td>

<td>Passed APC review, up for full faculty review.</td>

</tr>

<tr style="background-color: pink;">

<td>4</td>

<td>Passed full faculty review, sent to registrar to be updated.</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr class="odd">

<td class="field">staffing</td>

<td class="type">str</td>

<td class="desc">A description of any staffing implications of the course. May contain who can teach the course?</td>

</tr>

<tr>

<td class="field">rationale</td>

<td class="type">str</td>

<td class="desc">Reasoning for changed proposed. This is a required explanantion for changing any course attributes.</td>

</tr>

<tr class="odd">

<td class="field">impact</td>

<td class="type">str</td>

<td class="desc">The impact on faculty, major programs, students or other factors.</td>

</tr>

<tr>

<td class="field">date</td>

<td class="type">datetime</td>

<td class="desc">The date the proposal was last revised.</td>

</tr>

<tr>

<td class="field">action</td>

<td class="type">str</td>

<td class="desc">The action to be taken upon the passing of the proposal. Currently only takes on the value "DEL" when a course is marked for deletion.</td>

</tr>

<tr class="odd">

<td class="field">oldCourse</td>

<td class="type">object</td>

<td class="desc">The course object that the user is changing. If the proposal fails, we leave this record untouched so we can revert back to the original. This will have the form of a [course](#course) entry.</td>

</tr>

<tr>

<td class="field">newCourse</td>

<td class="type">object</td>

<td class="desc">The new course object to replace the old course. This will be similar to the old_course, but with changes reflecting the proposed changes. If a proposal fails, we remove the record associated with the id in this field. If a propsal is approved, we replace the old_course with the new_course in the courses collection and place the old_course in the appropriate [archive](#archive) record. This will have the form of a [course](#course) entry.</td>

</tr>

<tr class="odd">

<td class="field">fees</td>

<td class="type">str</td>

<td class="desc">A list of fees and accompanying explanations. These are updated with each section, so we do not include them in the course definitions. These are only for consideration by the APC committee.</td>

</tr>

<tr>

<td class="field">est_enrollement</td>

<td class="type">object_id</td>

<td class="desc">This is the estimated enrollement for the class. This will often be the capacity of a class, but in some cases is used for section info, or number of students per section instead of class enrollement.</td>

</tr>

<tr class="odd">

<td class="field">instructors</td>

<td class="type">list(str)</td>

<td class="desc">A list of instructors qualified to teach this course.</td>

</tr>

<tr>

<td class="field">comments</td>

<td class="type">list(obj)</td>

<td class="desc">A list of comment objects to be displayed at the bottom of a proposal. The objects in this list have the user who wrote the comment, the date, and the comment's body.</td>

</tr>

<tr class="odd">

<td class="field">terms</td>

<td class="type">list(str)</td>

<td class="desc">A list of terms in which the course is/ will be offered. The complete list is as follows:

[FALL, SPRING, J_TERM, SUMMER SESSION I, SUMMER SESSION II]

</td>

</tr>

</tbody>

</table>

[Top](#top)  

### Departments

This is a static table listing all the departments and their abbreviations, name and division. These are also known as subjects.

<table>

<tbody>

<tr>

<th class="field">Field</th>

<th class="type">Type</th>

<th class="desc">Description</th>

</tr>

<tr class="odd">

<td class="field">name</td>

<td class="type">str</td>

<td class="desc">The full name of the department.</td>

</tr>

<tr>

<td class="field">abbrev</td>

<td class="type">str</td>

<td class="desc">The 3-5 character abbreviation for the department.</td>

</tr>

<tr class="odd">

<td class="field">division</td>

<td class="type">str</td>

<td class="desc">The division under which the department falls. Can be either 'Mathematics, Science, and Physical Education', 'History and Social Sciences', or 'Humanities and Fine Arts'.</td>

</tr>

</tbody>

</table>

### Archive

This collection is currently not supported. Coming Spring semester.

<table>

<tbody>

<tr>

<th class="field">Field</th>

<th class="type">Type</th>

<th class="desc">Description</th>

</tr>

<tr class="odd">

<td class="field">proposals</td>

<td class="type">Array</td>

<td class="desc">An array of objects. These are all previous proposals that have been modified. Most recent proposals for a given course are at the end. The last proposal in the array holds the current course in its 'newCourse' field.</td>

</tr>

<tr>

<td class="field">curr_course</td>

<td class="type">str</td>

<td class="desc">The object id of the current course to which this archive record refers. This is the same as proposals[-1].newCourse.id - it exists here for the purposes of lookup.</td>

</tr>

</tbody>

</table>

### General Education Requirements

A list of general education requirements that can be updated with an upcoming admin tool.

<table>
  <tbody>
    <tr>
      <td class="field">name</td>
      <td class="type">str</td>
      <td class="desc">The abbrevation for the gen ed. For example, INTCL, HIST, or QUANT.</td>
    </tr>
    <tr>
      <td class="field">title</td>
      <td class="type">str</td>
      <td class="desc">The full-length title of the gen ed. For example, Intercultural, History, or Quantitative.</td>
    </tr>
    <tr>
      <td class="field">effective</td>
      <td class="type">str</td>
      <td class="desc">The date the gen ed requirement came or will come into effect saved as a string in the format output by Date().toJSON(). For any gen ed requirement that existed before the system came into effect, the date field is set to <code>(new Date(1483, 11, 10)).toJSON() = "1483-12-10T06:00:00.000Z"</code>, Martin Luther's date of birth.</td>
    </tr>
    <tr>
      <td class="field">end</td>
      <td class="type">str</td>
      <td class="desc">The date the gen ed requirement ended or will end saved as a string in the format output by Date().toJSON(). A null value indicates no end date for the gen ed was set.</td>
    </tr>
  </tbody>
</table>

### Calendar Events

The list of events observed by the APC.

<table>
  <tbody>
    <tr>
      <td class="field">title</td>
      <td class="type">str</td>
      <td class="desc">A brief but descriptive title for the event.</td>
    </tr>
    <tr>
      <td class="field">date</td>
      <td class="type">str</td>
      <td class="desc">The date and time the event takes place in Date.prototype.toJSON() format.</td>
    </tr>
    <tr>
      <td class="field">tags</td>
      <td class="type">str array</td>
      <td class="desc">An array of strings with indefinite purpose. Used primarily for extensibility.</td>
    </tr>
    <tr>
      <td class="field">description</td>
      <td class="type">str</td>
      <td class="desc">A detailed description of the event.</td>
    </tr>
  </tbody>
</table>

**If you update the database, please make sure this document is updated as well.

[Top](#top)