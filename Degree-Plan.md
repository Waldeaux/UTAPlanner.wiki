# Schema

string majorName - descriptive name of major, e.g. Computer Science

int majorID - unique identifier for major

list\<course\> requiredCourses - all courses that a graduate MUST have completed

Designation(enum) graduateDesignation - degree plan classification, e.g. Science

Level(enum) degreeLevel - graduation level of degree
* Associate's
* Bachelor's
* Master's
* Doctorate

int technicalHours - technical hours required

List\<course\> technicalCourses - courses that qualify as technical electives

int mathHours - math hours required

List\<course\> mathCourses - courses that qualify as math electives

int scienceHours - science hours required

List\<course\> scienceCourses - courses that qualify as science electives

int philosophyHours - philosophy hours required

List\<course\> philosophyCourses - courses that qualify as philosophy electives

int creativeArtsHours - creative arts hours required

List\<course\> creativeArtsCourses - courses that qualify as creative arts electives