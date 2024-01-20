## `get_parameter_value`

### Purpose

This function is used to get the up-to-date value of a parameter.

### Input Argument

The function takes one argument:

- `@name`— A `VARCHAR(50)` type input which represents the name of the parameter.

### Return Value

The function returns a `VARCHAR(50)` type value which is the most recent value of the parameter identified by `@name`.

### Functionality

The function queries the `Parameter` table and returns the most recent value (`value`) of the parameter (`name`) that
matches the input argument (`@name`). The 'most recent' is determined by the latest `date` that is less than or equal to
the current timestamp (`CURRENT_TIMESTAMP`).

```sql
CREATE FUNCTION get_parameter_value(
    @name VARCHAR(50)
)
    RETURNS VARCHAR(50)
AS
BEGIN
    RETURN (SELECT TOP 1 value
            FROM Parameter
            WHERE name LIKE @name
              AND date <= CURRENT_TIMESTAMP
            ORDER BY date DESC);
END;
```

### Example usage

```sql
SELECT dbo.get_parameter_value('parameter_name') AS 'parameter_value';
```

## `is_internship_finished`

### Purpose

This function is used to determine if a student has finished their internship.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns an `BIT` type value. It returns `1` if the student has finished their internship, and `0`
otherwise.

### Functionality

The function checks the `StudentInternship` table for the student with the given `@student_id`. It then checks if
the `attended_days` is greater than or equal to the required attendance for the
internship (`internship_required_attendance`) and if the `exam_result` is greater than or equal to the required exam
result for the internship (`internship_exam_required_result`). Both required values are fetched using the `get_parameter_value`
function. If both conditions are met, the function returns `1`, indicating that the student has finished their
internship. Otherwise, it returns `0`.

```sql
CREATE FUNCTION is_internship_finished(
    @student_id INT
)
    RETURNS BIT
AS
BEGIN
    DECLARE @result BIT;
    IF EXISTS(SELECT *
              FROM StudentInternship
              WHERE student_id = @student_id
                AND exam_result >= CAST(dbo.get_parameter_value('internship_exam_required_result') AS INT))
        SET @result = 1;
    ELSE
        SET @result = 0;

    RETURN @result;
END;

```

### Example usage

```sql
SELECT dbo.is_internship_finished(1) as 'is_finished'
```

## `was_present_on_meeting`

### Purpose

This function is used to determine if a student was present at a specific meeting.

### Input Arguments

The function takes two arguments:

- `@student_id`— An `INT` type input which represents the ID of the student.
- `@meeting_id`— An `INT` type input which represents the ID of the meeting.

### Return Value

The function returns an `INT` type value. It returns `1` if the student was present at the meeting, and `0` otherwise.

### Functionality

The function checks the `StudentMeetingAttendance` table for a record with the given `@student_id` and `@meeting_id`. If
such a record exists, the function returns `1`, indicating that the student was present at the meeting. Otherwise, it
returns `0`.

```sql
CREATE FUNCTION was_present_on_meeting(
    @student_id INT,
    @meeting_id INT
)
    RETURNS BIT
AS
BEGIN
    DECLARE @result BIT;
    IF EXISTS(SELECT *
              FROM StudentMeetingAttendance
              WHERE student_id = @student_id
                AND meeting_id = @meeting_id)
        SET @result = 1;
    ELSE
        SET @result = 0;

    RETURN @result;
END;
```

### Example usage

```sql
SELECT dbo.was_present_on_meeting(348, 1) as 'was_present'
```

## `get_student_info`

### Purpose

This function is used to retrieve all data for a specific student from the `Student` table.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns a table with all the columns from the `Student` table for the student with the given `@student_id`.

### Functionality

The function queries the `Student` table and returns all columns for the student with the given `@student_id`.

```sql
CREATE FUNCTION get_student_info(
    @student_id INT
)
    RETURNS TABLE
        AS
        RETURN(SELECT *
               FROM Student
               WHERE id = @student_id);
```

### Example usage

```sql
SELECT *
FROM dbo.get_student_info(1) as 'student_info'
```

## `get_teacher_info`

### Purpose

This function is used to retrieve all data for a specific teacher from the `Teacher` table.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a table with all the columns from the `Teacher` table for the teacher with the given `@teacher_id`.

### Functionality

The function queries the `Teacher` table and returns all columns for the teacher with the given `@teacher_id`.

```sql
CREATE FUNCTION get_teacher_info(
    @teacher_id INT
)
    RETURNS TABLE
        AS
        RETURN(SELECT *
               FROM Teacher
               WHERE id = @teacher_id);
```

### Example usage

```sql
SELECT *
FROM dbo.get_teacher_info(1) as 'teacher_info'
```

## `get_translator_info`

### Purpose

This function is used to retrieve all data for a specific translator from the `Translator` table.

### Input Argument

The function takes one argument:

- `@translator_id`— An `INT` type input which represents the ID of the translator.

### Return Value

The function returns a table with all the columns from the `Translator` table for the translator with the
given `@translator_id`.

### Functionality

The function queries the `Translator` table and returns all columns for the translator with the given `@translator_id`.

```sql
CREATE FUNCTION get_translator_info(
    @translator_id INT
)
    RETURNS TABLE
        AS
        RETURN(SELECT *
               FROM Translator
               WHERE id = @translator_id);
```

### Example usage

```sql
SELECT *
FROM dbo.get_translator_info(1) as 'translator_info'
```

## `get_last_semester`

### Purpose

This function is used to retrieve the last (highest numbered) semester for a specific studies program.

### Input Argument

The function takes one argument:

- `@studies_id`— An `INT` type input which represents the ID of the studies program.

### Return Value

The function returns an `INT` type value which is the number of the last semester for the studies program with the
given `@studies_id`.

### Functionality

The function queries the `Semester` table and returns the highest `number` (i.e., the last semester) for the studies
program with the given `@studies_id`.

```sql
CREATE FUNCTION get_last_semester(
    @studies_id INT
)
    RETURNS INT
AS
BEGIN
RETURN (SELECT TOP 1 number
        FROM Semester
        WHERE studies_id = @studies_id
        ORDER BY number DESC);
END;
```

### Example usage

```sql
SELECT dbo.get_last_semester(1) as 'last_semester'
```

## `is_enrolled_on_studies`

### Purpose

This function is used to determine if a student is enrolled in a specific studies program.

### Input Arguments

The function takes two arguments:

- `@student_id`— An `INT` type input which represents the ID of the student.
- `@studies_id`— An `INT` type input which represents the ID of the studies program.

### Return Value

The function returns an `INT` type value. It returns `1` if the student is enrolled in the studies program, and `0`
otherwise.

### Functionality

The function checks the `StudentStudies` table for a record with the given `@student_id` and `@studies_id`. If such a
record exists, the function returns `1`, indicating that the student is enrolled in the studies program. Otherwise, it
returns `0`.

```sql
CREATE FUNCTION is_enrolled_on_studies(
    @student_id INT,
    @studies_id INT
)
    RETURNS BIT
AS
BEGIN
    DECLARE @result BIT;
    IF EXISTS(SELECT *
              FROM StudentStudies
              WHERE student_id = @student_id
                AND studies_id = @studies_id)
        SET @result = 1;
    ELSE
        SET @result = 0;

    RETURN @result;
END;
```

### Example usage

```sql
SELECT dbo.is_enrolled_on_studies(1, 1) as 'is_enrolled'
```

## `get_studies_of_semester`

### Purpose

This function is used to retrieve the studies program ID associated with a specific semester.

### Input Argument

The function takes one argument:

- `@semester_id`— An `INT` type input which represents the ID of the semester.

### Return Value

The function returns an `INT` type value which is the ID of the studies program associated with the given `@semester_id`.

### Functionality

The function queries the `Semester` table and returns the `studies_id` for the semester with the given `@semester_id`.

```sql
CREATE FUNCTION get_studies_of_semester(
    @semester_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN (SELECT studies_id
            FROM Semester
            WHERE id = @semester_id);
END;
```

### Example usage

```sql
SELECT dbo.get_studies_of_semester(1) as 'studies_id'
```

## `get_student_basket`

### Purpose

This function is used to retrieve the ID of the most recently created open basket for a specific student.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns an `INT` type value which is the ID of the most recently created open basket for the student with
the given `@student_id`.

### Functionality

The function queries the `Basket` table and returns the `id` of the most recently created (`create_date`),
open (`state = 'open'`) basket for the student with the given `@student_id`.

```sql
CREATE FUNCTION get_student_basket(
    @student_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN (SELECT TOP 1 id
            FROM Basket
            WHERE student_id = @student_id
              AND state = 'open'
            ORDER BY create_date DESC);
END;
```

### Example usage

```sql
SELECT dbo.get_student_basket(1) as 'basket_id'
```

## `get_basket_items`

### Purpose

This function is used to retrieve all items in a specific basket.

### Input Argument

The function takes one argument:

- `@basket_id`— An `INT` type input which represents the ID of the basket.

### Return Value

The function returns a table with all the columns from the `BasketItem` table for the items in the basket with the
given `@basket_id`.

### Functionality

The function queries the `BasketItem` table and returns all columns for the items in the basket with the
given `@basket_id`.

```sql
CREATE FUNCTION get_basket_items(
    @basket_id INT
)
    RETURNS TABLE AS
        RETURN(SELECT *
               FROM BasketItem
               WHERE basket_id = @basket_id);
```

### Example usage

```sql
SELECT * FROM dbo.get_basket_items(3)
```

## `studies_start_date`

### Purpose

This function is used to retrieve the start date of the first semester of a specific study program.

### Input Argument

The function takes one argument:

- `@studies_id`— An `INT` type input which represents the ID of the studies.

### Return Value

The function returns a `DATE` type value which is the start date of the first semester (`number` is the smallest) of the studies with the given `@studies_id`.

### Functionality

The function queries the `Semester` table and returns the `start_date` of the first semester for the studies with the given `@studies_id`.

```sql
CREATE FUNCTION studies_start_date(
    @studies_id INT
)
    RETURNS DATE
AS
BEGIN
    RETURN (SELECT TOP 1 start_date
            FROM Semester
            WHERE studies_id = @studies_id
            ORDER BY number);
END;
```
### Example usage

```sql
SELECT dbo.studies_start_date(1) as 'start_date'
```

## `course_start_date`

### Purpose

This function is used to retrieve the start date of the first module of a specific course.

### Input Argument

The function takes one argument:

- `@course_id`— An `INT` type input which represents the ID of the course.

### Return Value

The function returns a `DATE` type value which is the start date of the first module (`start_date` is the earliest) of the course with the given `@course_id`.

### Functionality

The function queries the `Module` table and returns the `start_date` of the first module for the course with the given `@course_id`.

```sql
CREATE FUNCTION course_start_date(
    @course_id INT
)
    RETURNS DATE
AS
BEGIN
    RETURN (SELECT TOP 1 start_date
            FROM Module
            WHERE course_id = @course_id
            ORDER BY start_date);
END;
```
### Example usage

```sql
SELECT dbo.course_start_date(1) as 'start_date'
```

## `get_parameter_history`

### Purpose

This function is used to retrieve the history of a specific parameter from the `Parameter` table.

### Input Argument

The function takes one argument:

- `@parameter_name`— A `VARCHAR(50)` type input which represents the name of the parameter.

### Return Value

The function returns a table with two columns: `value` and `date`. The `value` column represents the value of the parameter and the `date` column represents the date when that value was set.

### Functionality

The function queries the `Parameter` table and returns the `value` and `date` for the parameter with the given `@parameter_name`, ordered by `date` in descending order.

```sql
CREATE FUNCTION get_parameter_history(
    @parameter_name VARCHAR(50)
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT TOP 100 PERCENT value, date
                FROM Parameter
                WHERE name = @parameter_name
                ORDER BY date DESC
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.get_parameter_history('parameter_name')
```

## `course_advance_income`

### Purpose

This function is used to calculate the total advance income for a specific course.

### Input Argument

The function takes one argument:

- `@course_id`— An `INT` type input which represents the ID of the course.

### Return Value

The function returns an `INT` type value which is the total advance income for the course with the given `@course_id`. The advance income is calculated as the sum of the `advance_price` of the course for all students who have not made the full payment (`full_payment_date IS NULL`).

### Functionality

The function queries the `Course` and `StudentCourse` tables and returns the sum of the `advance_price` for the course with the given `@course_id`, considering only those students who have not made the full payment. If there are no such students, the function returns 0 (`ISNULL` is used to handle this case).

```sql
CREATE FUNCTION course_advance_income(
    @course_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN
        (SELECT ISNULL((SELECT SUM(Course.advance_price)
                        FROM Course
                                 INNER JOIN StudentCourse
                                            ON Course.id = StudentCourse.course_id AND
                                               StudentCourse.full_payment_date IS NULL
                        WHERE Course.id = @course_id
                        GROUP BY Course.id), 0));
END;
```
### Example usage

```sql
SELECT dbo.course_advance_income(1) as 'advance_income'
```

## `course_full_income`

### Purpose

This function is used to calculate the total full income for a specific course.

### Input Argument

The function takes one argument:

- `@course_id`— An `INT` type input which represents the ID of the course.

### Return Value

The function returns an `INT` type value which is the total full income for the course with the given `@course_id`. The full income is calculated as the sum of the `price` of the course for all students who have made the full payment (`full_payment_date IS NOT NULL`).

### Functionality

The function queries the `Course` and `StudentCourse` tables and returns the sum of the `price` for the course with the given `@course_id`, considering only those students who have made the full payment. If there are no such students, the function returns 0 (`ISNULL` is used to handle this case).

```sql
CREATE FUNCTION course_full_income(
    @course_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN
        (SELECT ISNULL((SELECT SUM(Course.price)
                        FROM Course
                                 INNER JOIN StudentCourse
                                            ON Course.id = StudentCourse.course_id AND
                                               StudentCourse.full_payment_date IS NOT NULL
                        WHERE Course.id = @course_id
                        GROUP BY Course.id), 0));
END;
```
### Example usage

```sql
SELECT dbo.course_full_income(1) as 'full_income'
```

## `studies_registration_income`

### Purpose

This function is used to calculate the total registration income for a specific study program.

### Input Argument

The function takes one argument:

- `@studies_id`— An `INT` type input which represents the ID of the studies.

### Return Value

The function returns an `INT` type value which is the total registration income for the studies with the given `@studies_id`. The registration income is calculated as the sum of the `registration_price` of the studies for all students who are registered for it.

### Functionality

The function queries the `Studies` and `StudentStudies` tables and returns the sum of the `registration_price` for the studies with the given `@studies_id`. If there are no students registered for the studies, the function returns 0 (`ISNULL` is used to handle this case).

```sql
CREATE FUNCTION studies_registration_income(
    @studies_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN
        (SELECT ISNULL((SELECT SUM(Studies.registration_price)
                        FROM Studies
                                 INNER JOIN StudentStudies
                                            ON Studies.id = StudentStudies.studies_id
                        WHERE Studies.id = @studies_id
                        GROUP BY Studies.id), 0));
END;
```
### Example usage

```sql
SELECT dbo.studies_registration_income(1) as 'registration_income'
```

## `semester_income`

### Purpose

This function is used to calculate the total income for a specific semester.

### Input Argument

The function takes one argument:

- `@semester_id`— An `INT` type input which represents the ID of the semester.

### Return Value

The function returns an `INT` type value which is the total income for the semester with the given `@semester_id`. The income is calculated as the sum of the `price` of the semester for all students who are enrolled in it.

### Functionality

The function queries the `Semester` and `StudentSemester` tables and returns the sum of the `price` for the semester with the given `@semester_id`. If there are no students enrolled in the semester, the function returns 0 (`ISNULL` is used to handle this case).

```sql
CREATE FUNCTION semester_income(
    @semester_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN
        (SELECT ISNULL((SELECT SUM(Semester.price)
                        FROM Semester
                                 INNER JOIN StudentSemester
                                            ON Semester.id = StudentSemester.semester_id
                        WHERE Semester.id = @semester_id
                        GROUP BY Semester.id), 0));
END;
```
### Example usage

```sql
SELECT dbo.semester_income(1) as 'semester_income'
```

## `students_enrolled_on_studies`

### Purpose

This function is used to retrieve the list of students enrolled in a specific study program.

### Input Argument

The function takes one argument:

- `@studies_id`— An `INT` type input which represents the ID of the studies.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who are enrolled in the studies with the given `@studies_id`.

### Functionality

The function queries the `Student` and `StudentStudies` tables and returns the `id`, `first_name`, and `last_name` for the students who are enrolled in the studies with the given `@studies_id`.

```sql
CREATE FUNCTION students_enrolled_on_studies(
    @studies_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentStudies ON Student.id = StudentStudies.student_id
                WHERE StudentStudies.studies_id = @studies_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_enrolled_on_studies(1)
```

## `students_enrolled_on_course`

### Purpose

This function is used to retrieve the list of students enrolled in a specific course.

### Input Argument

The function takes one argument:

- `@course_id`— An `INT` type input which represents the ID of the course.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who are enrolled in the course with the given `@course_id`.

### Functionality

The function queries the `Student` and `StudentCourse` tables and returns the `id`, `first_name`, and `last_name` for the students who are enrolled in the course with the given `@course_id`.

```sql
CREATE FUNCTION students_enrolled_on_course(
    @course_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentCourse ON Student.id = StudentCourse.student_id
                WHERE StudentCourse.course_id = @course_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_enrolled_on_course(1)
```

## `students_enrolled_on_webinar`

### Purpose

This function is used to retrieve the list of students enrolled in a specific webinar.

### Input Argument

The function takes one argument:

- `@webinar_id`— An `INT` type input which represents the ID of the webinar.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who are enrolled in the webinar with the given `@webinar_id`.

### Functionality

The function queries the `Student` and `StudentWebinar` tables and returns the `id`, `first_name`, and `last_name` for the students who are enrolled in the webinar with the given `@webinar_id`.

```sql
CREATE FUNCTION students_enrolled_on_webinar(
    @webinar_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentWebinar ON Student.id = StudentWebinar.student_id
                WHERE StudentWebinar.webinar_id = @webinar_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_enrolled_on_webinar(1
```

## `students_enrolled_on_semester`

### Purpose

This function is used to retrieve the list of students enrolled in a specific semester.

### Input Argument

The function takes one argument:

- `@semester_id`— An `INT` type input which represents the ID of the semester.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who are enrolled in the semester with the given `@semester_id`.

### Functionality

The function queries the `Student` and `StudentSemester` tables and returns the `id`, `first_name`, and `last_name` for the students who are enrolled in the semester with the given `@semester_id`.

```sql
CREATE FUNCTION students_enrolled_on_semester(
    @semester_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentSemester ON Student.id = StudentSemester.student_id
                WHERE StudentSemester.semester_id = @semester_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_enrolled_on_semester(1)
```

## `students_enrolled_on_meeting`

### Purpose

This function is used to retrieve the list of students enrolled in a specific meeting. The meeting can be associated with a standalone meeting, a course module, or a semester subject.

### Input Argument

The function takes one argument:

- `@meeting_id`— An `INT` type input which represents the ID of the meeting.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who are enrolled in the meeting with the given `@meeting_id`.

### Functionality

The function queries the `Student`, `StudentMeeting`, `StudentCourse`, `Course`, `Module`, `Meeting`, `StudentSemester`, `Semester`, and `Subject` tables and returns the `id`, `first_name`, and `last_name` for the students who are enrolled in the meeting with the given `@meeting_id`. The meeting can be associated with a standalone meeting, a course module, or a semester subject.

```sql
CREATE FUNCTION students_enrolled_on_meeting(
    @meeting_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT TOP 100 PERCENT *
                FROM (SELECT Student.id, Student.first_name, Student.last_name
                      FROM Student
                               INNER JOIN StudentMeeting ON Student.id = StudentMeeting.student_id
                      WHERE StudentMeeting.meeting_id = @meeting_id

                      UNION

                      SELECT Student.id, Student.first_name, Student.last_name
                      FROM Student
                               INNER JOIN StudentCourse ON Student.id = StudentCourse.student_id
                               INNER JOIN Course ON Course.id = StudentCourse.course_id
                               INNER JOIN Module ON Module.course_id = Course.id
                               INNER JOIN Meeting ON Meeting.module_id = Module.id
                      WHERE Meeting.id = @meeting_id

                      UNION

                      SELECT Student.id, Student.first_name, Student.last_name
                      FROM Student
                               INNER JOIN StudentSemester ON Student.id = StudentSemester.student_id
                               INNER JOIN Semester ON Semester.id = StudentSemester.semester_id
                               INNER JOIN Subject ON Subject.semester_id = Semester.id
                               INNER JOIN Meeting ON Meeting.subject_id = Subject.id
                      WHERE Meeting.id = @meeting_id) as Students
                ORDER BY Students.id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_enrolled_on_meeting(1)
```

## `students_present_on_meeting`

### Purpose

This function is used to retrieve the list of students who were present at a specific meeting.

### Input Argument

The function takes one argument:

- `@meeting_id`— An `INT` type input which represents the ID of the meeting.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who were present at the meeting with the given `@meeting_id`.

### Functionality

The function queries the `Student` and `StudentMeetingAttendance` tables and returns the `id`, `first_name`, and `last_name` for the students who were present at the meeting with the given `@meeting_id`.

```sql
CREATE FUNCTION students_present_on_meeting(
    @meeting_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT TOP 100 PERCENT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentMeetingAttendance AS Attendance ON Student.id = Attendance.student_id
                WHERE Attendance.meeting_id = @meeting_id
                ORDER BY Student.id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.students_present_on_meeting(1)
```

## `meeting_attendance_list`

### Purpose

This function is used to retrieve the attendance list of students for a specific meeting.

### Input Argument

The function takes one argument:

- `@meeting_id`— An `INT` type input which represents the ID of the meeting.

### Return Value

The function returns a table with four columns: `id`, `first_name`, `last_name`, and `present`. These columns represent the ID, first name, and last name of the students who are enrolled in the meeting with the given `@meeting_id`, and a boolean value indicating whether each student was present at the meeting.

### Functionality

The function queries the `Student` and `StudentMeetingAttendance` tables and returns the `id`, `first_name`, `last_name`, and attendance status (`present`) for the students who are enrolled in the meeting with the given `@meeting_id`. The attendance status is determined by the `dbo.was_present_on_meeting` function.

```sql
CREATE FUNCTION meeting_attendance_list(
    @meeting_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT TOP 100 PERCENT Students.id,
                                       Students.first_name,
                                       Students.last_name,
                                       dbo.was_present_on_meeting(Students.id, @meeting_id) AS present
                FROM dbo.students_enrolled_on_meeting(@meeting_id) AS Students
                ORDER BY Students.id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.meeting_attendance_list(1)
```

## `does_meetings_overlap`

### Purpose

This function is used to check if two meetings overlap.

### Input Arguments

The function takes two arguments:

- `@meeting1_id`— An `INT` type input which represents the ID of the first meeting.
- `@meeting2_id`— An `INT` type input which represents the ID of the second meeting.

### Return Value

The function returns a `BIT` type value which indicates whether the two meetings overlap. It returns 1 if the meetings overlap, and 0 otherwise.

### Functionality

The function queries the `Meeting` table to get the start time and length of each meeting. It calculates the end time of each meeting by adding the length to the start time. It then checks if the meetings overlap by comparing the start and end times.

```sql
CREATE FUNCTION does_meetings_overlap(
    @meeting1_id INT,
    @meeting2_id INT
)
    RETURNS BIT
AS
BEGIN
    DECLARE @meeting1_start DATETIME = (SELECT datetime FROM Meeting WHERE Meeting.id = @meeting1_id)
    DECLARE @meeting1_end DATETIME = (DATEADD(MINUTE, (SELECT length FROM Meeting WHERE Meeting.id = @meeting1_id),
                                              @meeting1_start))
    DECLARE @meeting2_start DATETIME = (SELECT datetime FROM Meeting WHERE Meeting.id = @meeting2_id)
    DECLARE @meeting2_end DATETIME = (DATEADD(MINUTE, (SELECT length FROM Meeting WHERE Meeting.id = @meeting2_id),
                                              @meeting2_start))
    DECLARE @result BIT
    IF (@meeting1_start < @meeting2_end AND @meeting2_start < @meeting1_end)
        SET @result = 1;
    ELSE
        SET @result = 0;
    RETURN @result;
END;
```
### Example usage

```sql
SELECT dbo.does_meetings_overlap(1, 2) as 'overlap'
```

## `student_meetings`

### Purpose

This function is used to retrieve the list of meetings that a specific student is enrolled in. The meetings can be standalone meetings, part of a course module, or part of a semester subject.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns a table with all the columns from the `Meeting` table for the meetings that the student with the given `@student_id` is enrolled in.

### Functionality

The function queries the `StudentMeeting`, `StudentCourse`, `Course`, `Module`, `Meeting`, `StudentSemester`, `Semester`, and `Subject` tables and returns all columns from the `Meeting` table for the meetings that the student with the given `@student_id` is enrolled in. The meetings can be standalone meetings, part of a course module, or part of a semester subject.

```sql
CREATE FUNCTION student_meetings(
    @student_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Meeting.*
                FROM StudentMeeting
                         INNER JOIN Meeting ON StudentMeeting.meeting_id = Meeting.id
                WHERE StudentMeeting.student_id = @student_id

                UNION

                SELECT Meeting.*
                FROM StudentCourse
                         INNER JOIN Course ON StudentCourse.course_id = Course.id
                         INNER JOIN Module ON Course.id = Module.course_id
                         INNER JOIN Meeting ON Module.id = Meeting.module_id
                WHERE StudentCourse.student_id = @student_id

                UNION

                SELECT Meeting.*
                FROM StudentSemester
                         INNER JOIN Semester ON StudentSemester.semester_id = Semester.id
                         INNER JOIN Subject ON Semester.id = Subject.semester_id
                         INNER JOIN Meeting ON Subject.id = Meeting.subject_id
                WHERE StudentSemester.student_id = @student_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.student_meetings(1)
```

## `teacher_meetings`

### Purpose

This function is used to retrieve the list of meetings that a specific teacher is associated with. The meetings can be ones where the teacher is a substitute, part of a course module, or part of a semester subject.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a table with all the columns from the `Meeting` table for the meetings that the teacher with the given `@teacher_id` is associated with.

### Functionality

The function queries the `Meeting`, `Module`, and `Subject` tables and returns all columns from the `Meeting` table for the meetings that the teacher with the given `@teacher_id` is associated with. The meetings can be ones where the teacher is a substitute, part of a course module, or part of a semester subject.

```sql
CREATE FUNCTION teacher_meetings(
    @teacher_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT *
                FROM Meeting
                WHERE Meeting.substituting_teacher_id = @teacher_id

                UNION

                SELECT Meeting.*
                FROM Module
                         INNER JOIN Meeting ON Module.id = Meeting.module_id AND
                                               Meeting.substituting_teacher_id IS NULL
                WHERE Module.teacher_id = @teacher_id

                UNION

                SELECT Meeting.*
                FROM Subject
                         INNER JOIN Meeting ON Subject.id = Meeting.subject_id AND
                                               Meeting.substituting_teacher_id IS NULL
                WHERE Subject.teacher_id = @teacher_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.teacher_meetings(1)
```

## `teacher_subjects`

### Purpose

This function is used to retrieve the list of subjects taught by a specific teacher.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a table with two columns: `id` and `name`. These columns represent the ID and name of the subjects taught by the teacher with the given `@teacher_id`.

### Functionality

The function queries the `Subject` table and returns the `id` and `name` for the subjects taught by the teacher with the given `@teacher_id`.

```sql
CREATE FUNCTION teacher_subjects(
    @teacher_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Subject.id, Subject.name
                FROM Subject
                WHERE Subject.teacher_id = @teacher_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.teacher_subjects(1)
```

## `teacher_modules`

### Purpose

This function is used to retrieve the list of modules taught by a specific teacher.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a table with two columns: `course_title` and `module`. These columns represent the title of the course and the ID of the module taught by the teacher with the given `@teacher_id`.

### Functionality

The function queries the `Module` and `Course` tables and returns the `course_title` and `module` for the modules taught by the teacher with the given `@teacher_id`.

```sql
CREATE FUNCTION teacher_modules(
    @teacher_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Course.title AS course_title, Module.id as module
                FROM Module
                         INNER JOIN Course ON Module.course_id = Course.id
                WHERE Module.teacher_id = @teacher_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.teacher_modules(1)
```

## `teacher_webinars`

### Purpose

This function is used to retrieve the list of webinars taught by a specific teacher.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a table with two columns: `id` and `title`. These columns represent the ID and title of the webinars taught by the teacher with the given `@teacher_id`.

### Functionality

The function queries the `Webinar` table and returns the `id` and `title` for the webinars taught by the teacher with the given `@teacher_id`.

```sql
CREATE FUNCTION teacher_webinars(
    @teacher_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Webinar.id, Webinar.title
                FROM Webinar
                WHERE Webinar.teacher_id = @teacher_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.teacher_webinars(1)
```

## `translator_meetings`

### Purpose

This function is used to retrieve the list of meetings where a specific translator is involved.

### Input Argument

The function takes one argument:

- `@translator_id`— An `INT` type input which represents the ID of the translator.

### Return Value

The function returns a table with all the columns from the `Meeting` table for the meetings where the translator with the given `@translator_id` is involved.

### Functionality

The function queries the `Meeting` table and returns all columns for the meetings where the translator with the given `@translator_id` is involved.

```sql
CREATE FUNCTION translator_meetings(
    @translator_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT *
                FROM Meeting
                WHERE Meeting.translator_id = @translator_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.translator_meetings(1)
```

## `translator_webinars`

### Purpose

This function is used to retrieve the list of webinars where a specific translator is involved.

### Input Argument

The function takes one argument:

- `@translator_id`— An `INT` type input which represents the ID of the translator.

### Return Value

The function returns a table with two columns: `id` and `title`. These columns represent the ID and title of the webinars where the translator with the given `@translator_id` is involved.

### Functionality

The function queries the `Webinar` table and returns the `id` and `title` for the webinars where the translator with the given `@translator_id` is involved.

```sql
CREATE FUNCTION translator_webinars(
    @translator_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Webinar.id, Webinar.title
                FROM Webinar
                WHERE Webinar.translator_id = @translator_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.translator_webinars(1)
```

## `student_overlapping_meetings`

### Purpose

This function is used to check if a specific student has overlapping meetings.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns a `BIT` value. If the student has overlapping meetings, it returns `1`. Otherwise, it returns `0`.

### Functionality

The function queries the `student_meetings` table and checks if there are any overlapping meetings for the student with the given `@student_id`. It uses the `does_meetings_overlap` function to check for overlapping meetings.

```sql
CREATE FUNCTION student_overlapping_meetings(
    @student_id INT
)
    RETURNS BIT
BEGIN
    RETURN (SELECT MAX(CAST(dbo.does_meetings_overlap(id, next_meeting_id) AS INT))
            FROM (SELECT id, LEAD(id) OVER (ORDER BY datetime) AS next_meeting_id
                  FROM dbo.student_meetings(@student_id)) AS Meetings
            WHERE Meetings.next_meeting_id IS NOT NULL)
END;
GO
```
### Example usage

```sql
SELECT dbo.student_overlapping_meetings(1) as 'overlapping'
```

## `teacher_overlapping_meetings`

### Purpose

This function is used to check if a specific teacher has any overlapping meetings.

### Input Argument

The function takes one argument:

- `@teacher_id`— An `INT` type input which represents the ID of the teacher.

### Return Value

The function returns a `BIT` type value which indicates whether the teacher with the given `@teacher_id` has any overlapping meetings. It returns 1 if there are overlapping meetings, and 0 otherwise.

### Functionality

The function queries the `Meeting` table and checks for overlapping meetings for the teacher with the given `@teacher_id`. It uses the `dbo.does_meetings_overlap` function to check for overlaps between each meeting and the next one (ordered by `datetime`). If there are any overlaps, the function returns 1; otherwise, it returns 0.

```sql
CREATE FUNCTION teacher_overlapping_meetings(
    @teacher_id INT
)
    RETURNS BIT
BEGIN
    RETURN (SELECT MAX(CAST(dbo.does_meetings_overlap(id, next_meeting_id) AS INT))
            FROM (SELECT id, LEAD(id) OVER (ORDER BY datetime) AS next_meeting_id
                  FROM dbo.teacher_meetings(@teacher_id)) AS Meetings
            WHERE Meetings.next_meeting_id IS NOT NULL)
END;
GO
```
### Example usage

```sql
SELECT dbo.teacher_overlapping_meetings(1) as 'overlapping'
```

## `translator_overlapping_meetings`

### Purpose

This function is used to check if a specific translator has overlapping meetings.

### Input Argument

The function takes one argument:

- `@translator_id`— An `INT` type input which represents the ID of the translator.

### Return Value

The function returns a `BIT` value. If the translator has overlapping meetings, it returns `1`. Otherwise, it returns `0`.

### Functionality

The function queries the `translator_meetings` table and checks if there are any overlapping meetings for the translator with the given `@translator_id`. It uses the `does_meetings_overlap` function to check for overlapping meetings.

```sql
CREATE FUNCTION translator_overlapping_meetings(
    @translator_id INT
)
    RETURNS BIT
BEGIN
    RETURN (SELECT MAX(CAST(dbo.does_meetings_overlap(id, next_meeting_id) AS INT))
            FROM (SELECT id, LEAD(id) OVER (ORDER BY datetime) AS next_meeting_id
                  FROM dbo.translator_meetings(@translator_id)) AS Meetings
            WHERE Meetings.next_meeting_id IS NOT NULL)
END;
GO
```
### Example usage

```sql
SELECT dbo.translator_overlapping_meetings(1) as 'overlapping'
```

## `studies_graduates`

### Purpose

This function is used to retrieve the list of students who have graduated from a specific study program.

### Input Argument

The function takes one argument:

- `@studies_id`— An `INT` type input which represents the ID of the studies.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who have graduated from the studies with the given `@studies_id`.

### Functionality

The function queries the `Student` and `StudentStudies` tables and returns the `id`, `first_name`, and `last_name` for the students who have graduated from the studies with the given `@studies_id`. A student is considered to have graduated if their `credit_date` in the `StudentStudies` table is not null.

```sql
CREATE FUNCTION studies_graduates(
    @studies_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentStudies ON StudentStudies.student_id = Student.id AND
                                                      StudentStudies.credit_date IS NOT NULL AND
                                                      StudentStudies.studies_id = @studies_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.studies_graduates(1)
```

## `course_graduates`

### Purpose

This function is used to retrieve the list of students who have graduated from a specific course.

### Input Argument

The function takes one argument:

- `@course_id`— An `INT` type input which represents the ID of the course.

### Return Value

The function returns a table with three columns: `id`, `first_name`, and `last_name`. These columns represent the ID, first name, and last name of the students who have graduated from the course with the given `@course_id`.

### Functionality

The function queries the `Student` and `StudentCourse` tables and returns the `id`, `first_name`, and `last_name` for the students who have graduated from the course with the given `@course_id`.

```sql
CREATE FUNCTION course_graduates(
    @course_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Student.id, Student.first_name, Student.last_name
                FROM Student
                         INNER JOIN StudentCourse ON StudentCourse.student_id = Student.id AND
                                                     StudentCourse.credit_date IS NOT NULL AND
                                                     StudentCourse.course_id = @course_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.course_graduates(1)
```

## `room_meetings`

### Purpose

This function is used to retrieve the list of meetings that are held in a specific room. The meetings can be ones where the room is a substitute, part of a course module, or part of a semester subject.

### Input Argument

The function takes one argument:

- `@room_id`— An `INT` type input which represents the ID of the room.

### Return Value

The function returns a table with all the columns from the `Meeting` table for the meetings that are held in the room with the given `@room_id`.

### Functionality

The function queries the `Meeting`, `Module`, and `Subject` tables and returns all columns from the `Meeting` table for the meetings that are held in the room with the given `@room_id`. The meetings can be ones where the room is a substitute, part of a course module, or part of a semester subject.

```sql
CREATE FUNCTION room_meetings(
    @room_id INT
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT *
                FROM Meeting
                WHERE Meeting.substituting_room_id = @room_id

                UNION

                SELECT Meeting.*
                FROM Module
                         INNER JOIN Meeting ON Module.id = Meeting.module_id AND
                                               Meeting.substituting_room_id IS NULL
                WHERE Module.room_id = @room_id

                UNION

                SELECT Meeting.*
                FROM Subject
                         INNER JOIN Meeting ON Subject.id = Meeting.subject_id AND
                                               Meeting.substituting_room_id IS NULL
                WHERE Subject.room_id = @room_id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.room_meetings(1)
```

## `room_overlapping_meetings`

### Purpose

This function is used to check if a specific room has overlapping meetings.

### Input Argument

The function takes one argument:

- `@room_id`— An `INT` type input which represents the ID of the room.

### Return Value

The function returns a `BIT` value. If the room has overlapping meetings, it returns `1`. Otherwise, it returns `0`.

### Functionality

The function queries the `room_meetings` table and checks if there are any overlapping meetings for the room with the given `@room_id`. It uses the `does_meetings_overlap` function to check for overlapping meetings.

```sql
CREATE FUNCTION room_overlapping_meetings(
    @room_id INT
)
    RETURNS BIT
BEGIN
    RETURN (SELECT MAX(CAST(dbo.does_meetings_overlap(id, next_meeting_id) AS INT))
            FROM (SELECT id, LEAD(id) OVER (ORDER BY datetime) AS next_meeting_id
                  FROM dbo.room_meetings(@room_id)) AS Meetings
            WHERE Meetings.next_meeting_id IS NOT NULL)
END;
GO
```
### Example usage

```sql
SELECT dbo.room_overlapping_meetings(1) as 'overlapping'
```

## `basket_item_price`

### Purpose

This function is used to retrieve the price of a specific item in the basket. The item can be a course, meeting, studies, or webinar.

### Input Arguments

The function takes four optional arguments:

- `@course_id`— An `INT` type input which represents the ID of the course.
- `@meeting_id`— An `INT` type input which represents the ID of the meeting.
- `@studies_id`— An `INT` type input which represents the ID of the studies.
- `@webinar_id`— An `INT` type input which represents the ID of the webinar.

### Return Value

The function returns an `INT` type value which is the price of the item with the given ID. If the item is a course, it returns the `price` from the `Course` table. If the item is a meeting, it returns the `standalone_price` from the `Meeting` table. If the item is studies, it returns the `registration_price` from the `Studies` table. If the item is a webinar, it returns the `price` from the `Webinar` table.

### Functionality

The function queries the `Course`, `Meeting`, `Studies`, and `Webinar` tables and returns the price for the item with the given ID.

```sql
CREATE FUNCTION basket_item_price(
    @course_id INT = NULL,
    @meeting_id INT = NULL,
    @studies_id INT = NULL,
    @webinar_id INT = NULL
)
    RETURNS INT
AS
BEGIN
    DECLARE @price INT
    IF @course_id IS NOT NULL
        SET @price = (SELECT price FROM Course WHERE id = @course_id)
    ELSE
        IF @meeting_id IS NOT NULL
            SET @price = (SELECT standalone_price FROM Meeting WHERE id = @meeting_id)
        ELSE
            IF @studies_id IS NOT NULL
                SET @price = (SELECT registration_price FROM Studies WHERE id = @studies_id)
            ELSE
                IF @webinar_id IS NOT NULL
                    SET @price = (SELECT price FROM Webinar WHERE id = @webinar_id)
    RETURN @price
END;
GO
```
### Example usage

```sql
SELECT dbo.basket_item_price(@course_id = 1) as 'price'
```

## `failed_payments`

### Purpose

This function is used to retrieve the list of payments that have failed within a specific date range.

### Input Argument

The function takes two optional arguments:

- `@start_date`— A `DATE` type input which represents the start of the date range. If not provided, the function will consider all dates from the beginning.
- `@end_date`— A `DATE` type input which represents the end of the date range. If not provided, the function will consider all dates up to the present.

### Return Value

The function returns a table with two columns: `id` and `price`. The `id` column represents the ID of the basket. The `price` column represents the total price of the items in the basket, calculated using the `basket_item_price` function.

### Functionality

The function queries the `Basket` and `BasketItem` tables and returns the `id` and `price` for the baskets where the payment state is 'failed_payment' and the payment date is within the given date range.

```sql
CREATE FUNCTION failed_payments(
    @start_date DATE = NULL,
    @end_date DATE = NULL
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Basket.id,
                       CAST(SUM(dbo.basket_item_price(BasketItem.course_id, BasketItem.meeting_id,
                                                 BasketItem.studies_id,
                                                 BasketItem.webinar_id)) / 100.0 AS DECIMAL(10, 2)) AS price
                FROM Basket
                         INNER JOIN BasketItem ON BasketItem.basket_id = Basket.id
                WHERE state = 'failed_payment'
                  AND (@start_date IS NULL OR payment_date >= @start_date)
                  AND (@end_date IS NULL OR payment_date <= @end_date)
                GROUP BY Basket.id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.failed_payments('2021-01-01', '2021-12-31')
```

## `successful_payments`

### Purpose

This function is used to retrieve the list of payments that have been successful within a specific date range.

### Input Argument

The function takes two optional arguments:

- `@start_date`— A `DATE` type input which represents the start of the date range. If not provided, the function will consider all dates from the beginning.
- `@end_date`— A `DATE` type input which represents the end of the date range. If not provided, the function will consider all dates up to the present.

### Return Value

The function returns a table with two columns: `id` and `price`. The `id` column represents the ID of the basket. The `price` column represents the total price of the items in the basket, calculated using the `basket_item_price` function.

### Functionality

The function queries the `Basket` and `BasketItem` tables and returns the `id` and `price` for the baskets where the payment state is 'success_payment' and the payment date is within the given date range.

```sql
CREATE FUNCTION successful_payments(
    @start_date DATE = NULL,
    @end_date DATE = NULL
)
    RETURNS TABLE
        AS
        RETURN
            (
                SELECT Basket.id,
                       CAST(SUM(dbo.basket_item_price(BasketItem.course_id, BasketItem.meeting_id,
                                                 BasketItem.studies_id,
                                                 BasketItem.webinar_id)) / 100.0 AS DECIMAL(10, 2)) AS price
                FROM Basket
                         INNER JOIN BasketItem ON BasketItem.basket_id = Basket.id
                WHERE state = 'success_payment'
                  AND (@start_date IS NULL OR payment_date >= @start_date)
                  AND (@end_date IS NULL OR payment_date <= @end_date)
                GROUP BY Basket.id
            );
GO
```
### Example usage

```sql
SELECT * FROM dbo.successful_payments('2021-01-01', '2021-12-31')
```
