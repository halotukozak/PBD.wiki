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

# `is_internship_finished`

### Purpose

This function is used to determine if a student has finished their internship.

### Input Argument

The function takes one argument:

- `@student_id`— An `INT` type input which represents the ID of the student.

### Return Value

The function returns an `INT` type value. It returns `1` if the student has finished their internship, and `0`
otherwise.

### Functionality

The function checks the `InternshipStudent` table for the student with the given `@student_id`. It then checks if
the `attended_days` is greater than or equal to the required attendance for the
internship (`internship_required_attendance`) and if the `exam_result` is greater than or equal to the required exam
result for the internship (`internship_exam_required_result`). Both required values are fetched using the `getParameter`
function. If both conditions are met, the function returns `1`, indicating that the student has finished their
internship. Otherwise, it returns `0`.

```sql
CREATE FUNCTION is_internship_finished(
    @student_id INT
)
    RETURNS INT
AS
BEGIN
    DECLARE @result INT;
    IF EXISTS(SELECT *
              FROM InternshipStudent
              WHERE student_id = @student_id
                AND exam_result >= CAST(dbo.get_parameter('internship_exam_required_result') AS INT))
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

# `was_present_on_meeting`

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
    RETURNS INT
AS
BEGIN
    DECLARE @result INT;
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

# `get_student_info`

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

# `get_teacher_info`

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

# `get_translator_info`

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

# `get_last_semester`

### Purpose

This function is used to retrieve the last (highest numbered) semester for a specific study program.

### Input Argument

The function takes one argument:

- `@study_id`— An `INT` type input which represents the ID of the study program.

### Return Value

The function returns an `INT` type value which is the number of the last semester for the study program with the
given `@study_id`.

### Functionality

The function queries the `Semester` table and returns the highest `number` (i.e., the last semester) for the study
program with the given `@study_id`.

```sql
CREATE FUNCTION get_last_semester(
    @study_id INT
)
    RETURNS INT
AS
BEGIN
    RETURN (SELECT TOP 1 number
            FROM Semester
            WHERE studies_id = @study_id
            ORDER BY number DESC);
END;
```

### Example usage

```sql
SELECT dbo.get_last_semester(1) as 'last_semester'
```

# `is_enrolled_on_studies`

### Purpose

This function is used to determine if a student is enrolled in a specific study program.

### Input Arguments

The function takes two arguments:

- `@student_id`— An `INT` type input which represents the ID of the student.
- `@studies_id`— An `INT` type input which represents the ID of the study program.

### Return Value

The function returns an `INT` type value. It returns `1` if the student is enrolled in the study program, and `0`
otherwise.

### Functionality

The function checks the `StudentStudies` table for a record with the given `@student_id` and `@studies_id`. If such a
record exists, the function returns `1`, indicating that the student is enrolled in the study program. Otherwise, it
returns `0`.

```sql
CREATE FUNCTION is_enrolled_on_studies(
    @student_id INT,
    @studies_id INT
)
    RETURNS INT
AS
BEGIN
    DECLARE @result INT;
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

# `get_studies_of_semester`

### Purpose

This function is used to retrieve the study program ID associated with a specific semester.

### Input Argument

The function takes one argument:

- `@semester_id`— An `INT` type input which represents the ID of the semester.

### Return Value

The function returns an `INT` type value which is the ID of the study program associated with the given `@semester_id`.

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

# `get_student_basket`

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

# `get_basket_items`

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
SELECT *
FROM dbo.get_basket_items(3)
```
