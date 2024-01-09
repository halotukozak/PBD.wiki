```sql
CREATE TABLE Student
(
    id           int          NOT NULL IDENTITY (1, 1),
    name         varchar(50)  NOT NULL,
    surname      varchar(50)  NOT NULL,
    address      varchar(200) NOT NULL,
    email        varchar(50)  NOT NULL UNIQUE,
    phone_number varchar(20)  NOT NULL UNIQUE,

    PRIMARY KEY (id),
)
```sql

- id — An unique identifier of the student.
- name — A name of the student.
- surname — A surname of the student.
- address — A home address of the student.
- email — An email address of the student. Must be unique.
- phone_number — A phone number of the student. Must be unique.

```sql
CREATE TABLE Teacher
(
    id           int          NOT NULL IDENTITY (1, 1),
    name         varchar(50)  NOT NULL,
    surname      varchar(50)  NOT NULL,
    address      varchar(200) NOT NULL,
    email        varchar(50)  NOT NULL UNIQUE,
    phone_number varchar(20)  NOT NULL UNIQUE,

    PRIMARY KEY (id),
)
```

- id — An unique identifier of the teacher.
- name — A name of the teacher.
- surname — A surname of the teacher.
- address — An address of the teacher.
- email — An email of the teacher.
- phone_number d A phone number of the teacher.


```sql
CREATE TABLE Translator
(
    id           int          NOT NULL IDENTITY (1, 1),
    language     varchar(50)  NOT NULL,
    name         varchar(50)  NOT NULL,
    surname      varchar(50)  NOT NULL,
    address      varchar(200) NOT NULL,
    email        varchar(50)  NOT NULL UNIQUE,
    phone_number varchar(20)  NOT NULL UNIQUE,

    PRIMARY KEY (id),
)
```
- id — An unique identifier of the translator.
- language — A second language of the translator.
- name — A name of the translator.
- surname — A surname of the translator.
- address — An address of the translator.
- email — An email of the translator.
- phone_number — A phone number of the translator.

```sql
CREATE TABLE Webinar
(
    id            int                          NOT NULL IDENTITY (1, 1),
    price         int         DEFAULT 0        NOT NULL, --in Polish grosz
    date          date                         NOT NULL,
    url           varchar(200)                 NOT NULL UNIQUE,
    language      varchar(50) DEFAULT 'Polish' NOT NULL,
    translator_id int,
    teacher_id    int                          NOT NULL,

    PRIMARY KEY (id),

    FOREIGN KEY (translator_id) REFERENCES Translator (id) ON DELETE SET NULL,
    FOREIGN KEY (teacher_id) REFERENCES Teacher (id) ON DELETE NO ACTION,

    CONSTRAINT not_negative_webinar_price CHECK (price >= 0),
)
```
- id — An unique identifier of the webinar.
- price — A price (in Polish grosz) of the webinar. If the price is 0, then the webinar is free.
- date — A date of the webinar.
- url — An url to the webinar on the platform.
- language — A language in which the webinar will be held.
- translator_id — An unique identifier of the translator who will translate the webinar. If the webinar will be held in Polish, then this field is NULL.
- teacher_id — An unique identifier of the teacher who will lead the webinar.

```sql
CREATE TABLE Course
(
    id            int                          NOT NULL IDENTITY (1, 1),
    price         int                          NOT NULL, --in Polish grosz
    advance_price int                          NOT NULL, --in Polish grosz
    subject       varchar(100)                 NOT NULL,
    language      varchar(50) DEFAULT 'Polish' NOT NULL,
    student_limit int                          NOT NULL,

    PRIMARY KEY (id),

    CONSTRAINT positive_course_price CHECK (price > 0),
    CONSTRAINT not_negative_advance_price CHECK (advance_price >= 0),
    CONSTRAINT positive_course_student_limit CHECK (student_limit > 0),
)
```
- id — An unique identifier of the course.
- price — A price (in Polish grosz) of the course. Must be greater than 0.
- advance_price — An advance price (in Polish grosz) of the course. Must be greater or equal to 0.
- subject — A subject of the course.
- language — A language in which the course will be held.
- student_limit — A maximum number of students who can attend the course. Must be greater than 0.

```sql
CREATE TABLE Room
(
    id       int         NOT NULL IDENTITY (1, 1),
    number   varchar(10) NOT NULL,
    building varchar(50) NOT NULL,

    PRIMARY KEY (id),
)
```
- id — An unique identifier of the room.
- number — A number of the room.
- building — A building in which the room is located.

```sql
CREATE TABLE Module
(
    id         int         NOT NULL IDENTITY (1, 1),
    course_id  int         NOT NULL,
    type       varchar(15) NOT NULL,
    room_id    int,
    teacher_id int         NOT NULL,

    PRIMARY KEY (id),

    FOREIGN KEY (course_id) REFERENCES Course (id) ON DELETE CASCADE,
    FOREIGN KEY (room_id) REFERENCES Room (id) ON DELETE NO ACTION,
    FOREIGN KEY (teacher_id) REFERENCES Teacher (id) ON DELETE NO ACTION,

    CONSTRAINT type_and_room CHECK (
        type = 'hybrid' OR
        type = 'in_person' AND room_id IS NOT NULL OR
        type IN ('online_sync', 'online_async') AND room_id IS NULL
        ),
)
```

- id — An unique identifier of the module.
- course_id — An unique identifier of the course to which the module belongs.
- type — A type of the module. Can be one of the following values: hybrid, in_person, online_sync, online_async.
- room_id — An unique identifier of the room in which the module will be held. If the module will be held online, then this field must be NULL.
- teacher_id — An unique identifier of the teacher who will lead the module.

```sql
CREATE TABLE Studies
(
    id            int                          NOT NULL IDENTITY (1, 1),
    syllabus      varchar(5000),
    price         int                          NOT NULL, --in Polish grosz
    advance_price int                          NOT NULL, --in Polish grosz
    language      varchar(50) DEFAULT 'Polish' NOT NULL,
    student_limit int                          NOT NULL,

    PRIMARY KEY (id),

    CONSTRAINT positive_studies_price CHECK (price > 0),
    CONSTRAINT not_negative_advance_studies_price CHECK (advance_price >= 0),
    CONSTRAINT positive_studies_student_limit CHECK (student_limit > 0),
)
```
- id — An unique identifier of the studies.
- syllabus — A syllabus of the studies.
- price — A price (in Polish grosz) of the studies. Must be greater than 0.
- advance_price — An advance price (in Polish grosz) of the studies. Must be greater or equal to 0.
- language — A language in which the studies will be held. The default value is Polish.
- student_limit — A maximum number of students who can attend the studies. Must be greater than 0.

```sql
CREATE TABLE Semester
(
    id           int          NOT NULL IDENTITY (1, 1),
    number       int          NOT NULL,
    studies_id   int          NOT NULL,
    schedule_url varchar(200) NOT NULL,
    start_date   date         NOT NULL,
    end_date     date         NOT NULL,

    PRIMARY KEY (id),

    FOREIGN KEY (studies_id) REFERENCES Studies (id) ON DELETE NO ACTION,
    CONSTRAINT number_between_1_and_12 CHECK (number > 0 AND number <= 12),
    CONSTRAINT start_date_lower_end_date CHECK (start_date < end_date),
    UNIQUE (studies_id, number),
)
```

- id — An unique identifier of the semester.
- number — A number of the semester. Must be greater than 0 and less or equal to 12.
- studies_id — An unique identifier of the studies to which the semester belongs.
- schedule_url — An url to the schedule of the semester.
- start_date — A start date of the semester.
- end_date — An end date of the semester. Must be later than start_date.
- The combination of studies_id and number must be unique.

```sql
CREATE TABLE Subject
(
    id          int          NOT NULL IDENTITY (1, 1),
    name        varchar(200) NOT NULL,
    semester_id int          NOT NULL,
    teacher_id  int,

    PRIMARY KEY (id),

    FOREIGN KEY (semester_id) REFERENCES Semester (id) ON DELETE CASCADE,
    FOREIGN KEY (teacher_id) REFERENCES Teacher (id) ON DELETE SET NULL,
)
```

- id — An unique identifier of the subject.
- name — A name of the subject.
- semester_id — An unique identifier of the semester to which the subject belongs.
- teacher_id — An unique identifier of the teacher who will lead the subject. 

```sql
CREATE TABLE Internship
(
    id         int  NOT NULL IDENTITY (1, 1),
    studies_id int  NOT NULL,
    date       date NOT NULL,

    PRIMARY KEY (id),

    FOREIGN KEY (studies_id) REFERENCES Studies (id) ON DELETE CASCADE,
)
```
- id — An unique identifier of the internship.
- studies_id — An unique identifier of the studies to which the internship belongs.
- date — A date of the internship.
