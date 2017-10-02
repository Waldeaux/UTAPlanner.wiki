# Schema

string courseDepartment - department offering course

int courseNumber - course number

string courseName - course name, layman's name

string courseDescription - basic description of course from course catalog

bool fallAvailable - if class is typically available in fall

bool springAvailable - if class is typically available in spring

bool summerAvailable - if class is typically available in summer

List\<course\> prerequisites - all prerequisites for class

List\<course\> corequisites - all corequisites for class

Electives(enum) electives - elective credits fulfilled by class
* Technical(TECH)
* Math(MATH)
* Science(SCI)
* Philosophy(PHILO)

[Top](#schema)