Appendix  1:  Assignment  submission  Cover  Sheet

ASSIGNMENT  SUBMISSION  COVER  SHEET
STUDENT  ID
                                        	



STUDENT  NAMES	

                                                                                                      	

STUDENT  EMAIL	

	

COHORT                                                	

	

ASSIGNMENT  TITLE:    Introctudion to python programming              	

	

DATE  OF  	

SUBMISSION  	22/10/26

PROGRAMME  OF  
STUDY               Business intelligence Data Analytics
	
YEAR  OF  STUDY    2
	

Appendix  2  :  INTELLECTUAL  PROPERTY  STATEMENT

By  checking  the  box  below,  I  certify  that  this  assignment  is  my  own  work  and  is  free  from  plagiarism.  I  understand  that  the  assignment  may  be  checked  for  plagiarism  by  electronic  or  other  means  and  may  be  transferred  and  stored  in  a  database  for  the  purposes  of  data-matching  to  help  detect  plagiarism.  The  assignment  has  not  previously  been  submitted  for  assessment  in  any  other  unit  or  to  any  other  institution.  I
have  read  and  understood  the  Botswana  School  of  Business  Sciences    plagiarism  guidelines  policy.
☐  Agree                                                                                              Signature……Lmoampe……………………………….
                                                                                                             Date22/10/2026………………………………………….



# SECTION A: BASIC GRADING SYSTEM

# Ask for the number of students
num_students = int(input("Enter the number of students: "))

total_grade = 0
student_data = []

# Loop through each student
for i in range(num_students):
    print("\nStudent", i + 1)

    # Get student name
    name = input("Enter student's name: ")

    # Get and validate grade
    while True:
        grade = float(input("Enter grade (0 - 100): "))

        if 0 <= grade <= 100:
            break
        else:
            print("Invalid grade. Please enter a grade between 0 and 100.")

    # Add grade to total
    total_grade += grade

    # Store student information
    student_data.append((name, grade))

# Calculate class average
average = total_grade / num_students

# Display results
print("\n========== CLASS RESULTS ==========")
print("Class Total:", total_grade)
print("Class Average:", round(average, 2))

task b
# SECTION B: MULTIPLE SUBJECTS

# Subjects
subjects = ["Math", "English", "Science"]

# Ask for the number of students
num_students = int(input("Enter the number of students: "))

# List to store all students
students = []

# Collect student information
for i in range(num_students):
    print("\nStudent", i + 1)

    name = input("Enter student's name: ")

    grades = []

    # Get grades for each subject
    for subject in subjects:
        while True:
            grade = float(input("Enter " + subject + " grade (0 - 100): "))

            if 0 <= grade <= 100:
                break
            else:
                print("Invalid grade. Please enter a grade between 0 and 100.")

        grades.append(grade)

    # Store student as a tuple
    student = (name, grades)
    students.append(student)


# Calculate and display each student's average
print("\n========== STUDENT RESULTS ==========")

for name, grades in students:
    student_average = sum(grades) / len(grades)

    print(name)
    print("Math:", grades[0])
    print("English:", grades[1])
    print("Science:", grades[2])
    print("Average:", round(student_average, 2))
    print("-------------------------------------")


# Find highest and lowest grades for each subject
print("\n========== SUBJECT RESULTS ==========")

for i in range(len(subjects)):

    subject_grades = []

    # Collect all grades for the current subject
    for name, grades in students:
        subject_grades.append(grades[i])

    highest = max(subject_grades)
    lowest = min(subject_grades)

    print(subjects[i])
    print("Highest Grade:", highest)
    print("Lowest Grade:", lowest)
    print("-------------------------------------")


# Display summary table
print("\n========== SUMMARY TABLE ==========")

print(f"{'Name':<15}{'Math':<10}{'English':<10}{'Science':<10}{'Average':<10}")
print("-" * 55)

for name, grades in students:
    student_average = sum(grades) / len(grades)

    print(
        f"{name:<15}"
        f"{grades[0]:<10}"
        f"{grades[1]:<10}"
        f"{grades[2]:<10}"
        f"{student_average:<10.2f}"
    )

    """Section C: Dictionaries for student management.

Data model:
    students = {
        "Alice": {"Math": [90, 85], "English": [78], "Science": [88, 92]},
        "Bob":   {"Math": [70],     "English": [65, 80], "Science": [75]},
    }

Outer key  = student name
Inner key  = subject name
Inner value = list of grades for that subject
"""

SUBJECTS = ["Math", "English", "Science"]  # at least three; edit to add more


# ---------- input helpers ----------

def read_grade(prompt):
    """Prompt until the user enters a number from 0 to 100 (inclusive)."""
    while True:
        text = input(prompt).strip()
        try:
            grade = float(text)
        except ValueError:
            print("  Invalid input: please enter a number.")
            continue
        if 0 <= grade <= 100:
            return grade
        print("  Invalid grade: it must be between 0 and 100.")


def read_grades_for_subject(name, subject):
    """Read one or more grades for a subject; blank line finishes (min. 1)."""
    grades = [read_grade(f"  {subject} grade for {name} (0-100): ")]
    while True:
        text = input(f"  Another {subject} grade? (enter to finish, or type it): ").strip()
        if text == "":
            return grades
        try:
            value = float(text)
        except ValueError:
            print("  Invalid input: please enter a number.")
            continue
        if 0 <= value <= 100:
            grades.append(value)
        else:
            print("  Invalid grade: it must be between 0 and 100.")


def choose_subject():
    """Let the user pick a subject by name (case-insensitive). None if invalid."""
    print("Subjects: " + ", ".join(SUBJECTS))
    text = input("Subject: ").strip().lower()
    for subject in SUBJECTS:
        if subject.lower() == text:
            return subject
    print("  Unknown subject.")
    return None


# ---------- data helpers ----------

def find_name(students, name):
    """Return the stored key matching name (case-insensitive), else None."""
    for stored in students:
        if stored.lower() == name.strip().lower():
            return stored
    return None


def average(grades):
    return sum(grades) / len(grades) if grades else 0.0


def student_average(record):
    """Average across every grade in every subject."""
    all_grades = [g for grades in record.values() for g in grades]
    return average(all_grades)


# ---------- features ----------

def add_student(students):
    name = input("New student's name: ").strip()
    if not name:
        print("  Name cannot be empty.")
        return
    if find_name(students, name):
        print(f"  {name} already exists. Use 'Update' to change their grades.")
        return
    students[name] = {s: read_grades_for_subject(name, s) for s in SUBJECTS}
    print(f"  Added {name}.")


def update_student(students):
    name = find_name(students, input("Student to update: "))
    if name is None:
        print("  Student not found.")
        return
    subject = choose_subject()
    if subject is None:
        return
    print(f"  Current {subject} grades: {format_grades(students[name][subject])}")
    choice = input("  (a)dd a grade, or (r)eplace all grades? ").strip().lower()
    if choice == "a":
        students[name][subject].append(read_grade("  New grade (0-100): "))
    elif choice == "r":
        students[name][subject] = read_grades_for_subject(name, subject)
    else:
        print("  Cancelled.")
        return
    print(f"  Updated {name}'s {subject} grades.")


def remove_student(students):
    name = find_name(students, input("Student to remove: "))
    if name is None:
        print("  Student not found.")
        return
    del students[name]
    print(f"  Removed {name}.")


def view_subject(students):
    if not students:
        print("  No students yet.")
        return
    subject = choose_subject()
    if subject is None:
        return
    print(f"\nAll {subject} grades")
    print("-" * 40)
    for name, record in students.items():
        print(f"{name:<20} {format_grades(record[subject])}")


def search_student(students):
    name = find_name(students, input("Student to search for: "))
    if name is None:
        print("  Student not found.")
        return
    record = students[name]
    print(f"\n{name}")
    print("-" * 40)
    for subject, grades in record.items():
        print(f"{subject:<10} {format_grades(grades)}   (avg {average(grades):.2f})")
    print(f"Overall average: {student_average(record):.2f}")


def view_all(students):
    if not students:
        print("  No students yet.")
        return
    name_w = max(len("Name"), *(len(n) for n in students))
    header = f"{'Name':<{name_w}} | " + " | ".join(f"{s:>8}" for s in SUBJECTS) + f" | {'Average':>8}"
    print("\n" + "-" * len(header))
    print(header)
    print("-" * len(header))
    for name, record in students.items():
        cells = " | ".join(f"{average(record[s]):>8.2f}" for s in SUBJECTS)
        print(f"{name:<{name_w}} | {cells} | {student_average(record):>8.2f}")
    print("-" * len(header))
    print("(subject columns show each subject's average)")


def format_grades(grades):
    return ", ".join(f"{g:g}" for g in grades) if grades else "-"


# ---------- main menu ----------

MENU = """
=== Grade Manager ===
1. Add a student
2. Update a student's grades
3. Remove a student
4. View all grades for a subject
5. Search for a student
6. View all students
0. Quit
"""

ACTIONS = {
    "1": add_student,
    "2": update_student,
    "3": remove_student,
    "4": view_subject,
    "5": search_student,
    "6": view_all,
}


def main():
    students = {}
    while True:
        print(MENU)
        choice = input("Choose an option: ").strip()
        if choice == "0":
            print("Goodbye!")
            break
        action = ACTIONS.get(choice)
        if action is None:
            print("  Invalid option, try again.")
        else:
            action(students)

"""Section D: Functions, search/update, and error handling.
 
Same data model as Section C:
    students = {"Alice": {"Math": [90, 85], "English": [78], "Science": [88]}}
 
Design:
  * "Core" functions (parse_grade, calculate_average, add_student, ...) do one
    job, take everything they need as parameters, and RAISE ValueError or
    KeyError with an informative message when something is wrong.
  * "ui_" functions handle the keyboard, call the core functions inside
    try/except, and print those messages, so the program never crashes
    on bad input.
"""
 
SUBJECTS = ["Math", "English", "Science"]  # at least three; edit to add more
 
 
# =====================================================================
# Validation and calculation (core, reusable)
# =====================================================================
 
def parse_grade(text):
    """Convert text to a grade in [0, 100]. Raise ValueError if it is invalid."""
    try:
        grade = float(text)
    except (TypeError, ValueError):
        raise ValueError(f"'{text}' is not a number.") from None
    if not 0 <= grade <= 100:  # also rejects 'nan'
        raise ValueError(f"{text} is out of range; grades must be between 0 and 100.")
    return grade
 
 
def calculate_average(grades):
    """Average of a list of grades. Raise ValueError if there are none."""
    if not grades:
        raise ValueError("there are no grades to average.")
    return sum(grades) / len(grades)
 
 
def calculate_student_average(record):
    """Average over every grade in every subject of one student's record."""
    all_grades = [g for grades in record.values() for g in grades]
    return calculate_average(all_grades)
 
 
def find_student(students, name):
    """Return the stored name matching `name` (case-insensitive).
 
    Raise KeyError if there is no such student.
    """
    wanted = name.strip().lower()
    for stored in students:
        if stored.lower() == wanted:
            return stored
    raise KeyError(f"No student named '{name.strip()}' was found.")
 
 
def validate_subject(subject):
    """Return the canonical subject name (case-insensitive) or raise ValueError."""
    for known in SUBJECTS:
        if known.lower() == subject.strip().lower():
            return known
    raise ValueError(f"Unknown subject '{subject.strip()}'. Choose from: {', '.join(SUBJECTS)}.")
 
 
# =====================================================================
# Data operations (core, reusable)
# =====================================================================
 
def check_new_name(students, name):
    """Raise ValueError if `name` is blank or already used."""
    if not name.strip():
        raise ValueError("Student name cannot be empty.")
    try:
        find_student(students, name)
    except KeyError:
        return  # good: the name is free
    raise ValueError(f"'{name.strip()}' already exists. Use update to change their grades.")
 
 
def add_student(students, name, record):
    """Add a student. `record` maps each subject to a non-empty list of grades.
 
    Raise ValueError for a blank/duplicate name, missing subjects, or bad grades.
    """
    check_new_name(students, name)
    name = name.strip()
 
    clean = {}
    for subject in SUBJECTS:
        grades = record.get(subject)
        if not grades:
            raise ValueError(f"Missing grades for {subject}.")
        clean[subject] = [parse_grade(g) for g in grades]
    students[name] = clean
 
 
def update_grades(students, name, subject, grades, replace=False):
    """Add `grades` to a student's subject list, or replace the list.
 
    Raise KeyError (no such student) or ValueError (bad subject/grades).
    """
    stored = find_student(students, name)
    subject = validate_subject(subject)
    if not grades:
        raise ValueError("No grades were provided.")
    clean = [parse_grade(g) for g in grades]
    if replace:
        students[stored][subject] = clean
    else:
        students[stored].setdefault(subject, []).extend(clean)
 
 
def remove_student(students, name):
    """Remove a student by name. Raise KeyError if not found."""
    del students[find_student(students, name)]
 
 
# =====================================================================
# Display
# =====================================================================
 
def format_grades(grades):
    return ", ".join(f"{g:g}" for g in grades) if grades else "no data"
 
 
def display_student(name, record):
    """Print one student's grades per subject and their overall average."""
    print(f"\n{name}")
    print("-" * 40)
    for subject in SUBJECTS:
        grades = record.get(subject)  # .get: a missing subject is not a crash
        if grades:
            print(f"{subject:<10} {format_grades(grades)}   (avg {calculate_average(grades):.2f})")
        else:
            print(f"{subject:<10} no data")
    try:
        print(f"Overall average: {calculate_student_average(record):.2f}")
    except ValueError:
        print("Overall average: n/a (no grades recorded)")
 
 
def display_students_summary(students):
    """Print a table of every student's per-subject averages and overall average."""
    if not students:
        print("  There are no students to show yet.")
        return
 
    def cell(grades):
        try:
            return f"{calculate_average(grades):>8.2f}"
        except ValueError:
            return f"{'n/a':>8}"
 
    name_w = max(len("Name"), *(len(n) for n in students))
    header = f"{'Name':<{name_w}} | " + " | ".join(f"{s:>8}" for s in SUBJECTS) + f" | {'Average':>8}"
    line = "-" * len(header)
    print("\n" + line)
    print(header)
    print(line)
    for name, record in students.items():
        subject_cells = " | ".join(cell(record.get(s, [])) for s in SUBJECTS)
        all_grades = [g for grades in record.values() for g in grades]
        print(f"{name:<{name_w}} | {subject_cells} | {cell(all_grades)}")
    print(line)
    print("(subject columns show each subject's average)")
 
 
def display_subject(students, subject):
    """Print every student's grades for one subject."""
    print(f"\nAll {subject} grades")
    print("-" * 40)
    for name, record in students.items():
        print(f"{name:<20} {format_grades(record.get(subject))}")
 
 
# =====================================================================
# Keyboard input (with try/except retry loops)
# =====================================================================
 
def read_grade(prompt):
    """Prompt until a valid grade is entered; show why each attempt failed."""
    while True:
        try:
            return parse_grade(input(prompt).strip())
        except ValueError as error:
            print(f"  Invalid grade: {error}")
 
 
def read_grades_for_subject(name, subject):
    """Read one or more grades; an empty entry finishes (at least one required)."""
    grades = [read_grade(f"  {subject} grade for {name} (0-100): ")]
    while True:
        text = input(f"  Another {subject} grade? (enter to finish, or type it): ").strip()
        if text == "":
            return grades
        try:
            grades.append(parse_grade(text))
        except ValueError as error:
            print(f"  Invalid grade: {error}")
 
 
def read_subject():
    """Prompt until a known subject is entered; blank cancels (returns None)."""
    print("Subjects: " + ", ".join(SUBJECTS))
    while True:
        text = input("Subject (blank to cancel): ").strip()
        if not text:
            return None
        try:
            return validate_subject(text)
        except ValueError as error:
            print(f"  {error}")
 
 
# =====================================================================
# Menu actions (UI layer: catch errors and report them)
# =====================================================================
 
def ui_add_student(students):
    name = input("New student's name: ").strip()
    try:
        check_new_name(students, name)  # fail fast, before asking for every grade
        record = {s: read_grades_for_subject(name, s) for s in SUBJECTS}
        add_student(students, name, record)
        print(f"  Added {name}.")
    except ValueError as error:
        print(f"  Could not add student: {error}")
 
 
def search_and_update(students):
    """Find a student by name, show them, then optionally update their grades."""
    try:
        name = find_student(students, input("Student to search for: "))
    except KeyError as error:
        print(f"  {error.args[0]}")
        return
 
    display_student(name, students[name])
 
    if input("\nUpdate this student's grades? (y/n): ").strip().lower() != "y":
        return
    subject = read_subject()
    if subject is None:
        print("  Cancelled.")
        return
    mode = input("  (a)dd grades or (r)eplace all grades? ").strip().lower()
    if mode not in ("a", "r"):
        print("  Cancelled: please answer 'a' or 'r'.")
        return
    try:
        if mode == "a":
            grades = [read_grade("  New grade (0-100): ")]
        else:
            grades = read_grades_for_subject(name, subject)
        update_grades(students, name, subject, grades, replace=(mode == "r"))
        print(f"  Updated {name}'s {subject} grades.")
        display_student(name, students[name])
    except (KeyError, ValueError) as error:
        print(f"  Could not update: {error}")
 
 
def ui_remove_student(students):
    try:
        remove_student(students, input("Student to remove: "))
        print("  Student removed.")
    except KeyError as error:
        print(f"  {error.args[0]}")
 
 
def ui_view_subject(students):
    if not students:
        print("  There are no students to show yet.")
        return
    subject = read_subject()
    if subject is not None:
        display_subject(students, subject)
 
 
def ui_summary(students):
    display_students_summary(students)
 
 
# =====================================================================
# Main menu
# =====================================================================
 
MENU = """
=== Grade Manager ===
1. Add a student
2. Search for a student (and update grades)
3. Remove a student
4. View all grades for a subject
5. View students summary
0. Quit
"""
 
ACTIONS = {
    "1": ui_add_student,
    "2": search_and_update,
    "3": ui_remove_student,
    "4": ui_view_subject,
    "5": ui_summary,
}
 
 
def main():
    students = {}
    try:
        while True:
            print(MENU)
            choice = input("Choose an option: ").strip()
            if choice == "0":
                break
            action = ACTIONS.get(choice)
            if action is None:
                print("  Invalid option, please enter a number from the menu.")
            else:
                action(students)
    except (EOFError, KeyboardInterrupt):
        print()  # Ctrl-D / Ctrl-C: leave cleanly
    print("Goodbye!")
 
 
if __name__ == "__main__":
    main()

if __name__ == "__main__":
    main()
print("\nStudent Grades:")
for name, grade in student_data:
    print(name, "-", grade, "| Class Average:", round(average, 2))

    DEFAULT_SUBJECTS = ("Math", "English", "Science")
 
 
class GradingError(Exception):
    pass
 
 
class InvalidGradeError(GradingError, ValueError):
    pass
 
 
class InvalidNameError(GradingError, ValueError):
    pass
 
 
class InvalidSubjectError(GradingError, ValueError):
    pass
 
 
class InvalidOptionError(GradingError, ValueError):
    pass
 
 
class DuplicateStudentError(GradingError, ValueError):
    pass
 
 
class StudentNotFoundError(GradingError, LookupError):
    pass
 
 
def parse_grade(value):
    if isinstance(value, bool):
        raise InvalidGradeError(f"{value!r} is not a valid grade.")
    try:
        grade = float(value)
    except (TypeError, ValueError):
        raise InvalidGradeError(f"{value!r} is not a number.") from None
 
    if not (0 <= grade <= 100):
        raise InvalidGradeError(f"{value!r} is out of range, grades must be between 0 and 100.")
    return grade
 
 
def clean_name(name):
    if not isinstance(name, str):
        raise InvalidNameError("A student name must be text.")
    cleaned = " ".join(name.split())
    if cleaned == "":
        raise InvalidNameError("Student name cannot be empty.")
    return cleaned
 
 
def find_subject(subjects, subject):
    wanted = str(subject).strip().lower()
    for known in subjects:
        if known.lower() == wanted:
            return known
    raise InvalidSubjectError(
        f"Unknown subject {str(subject).strip()!r}. Choose from: {', '.join(subjects)}.")
 
 
def should_move_after(first_key, second_key, reverse):
    if reverse:
        return first_key < second_key
    return first_key > second_key
 
 
def insertion_sort(items, key, reverse=False):
    result = list(items)
    for i in range(1, len(result)):
        current = result[i]
        j = i - 1
        while j >= 0 and should_move_after(key(result[j]), key(current), reverse):
            result[j + 1] = result[j]
            j = j - 1
        result[j + 1] = current
    return result
 
 
def merge_sort(items, key, reverse=False):
    if len(items) <= 1:
        return list(items)
 
    middle = len(items) // 2
    left = merge_sort(items[:middle], key, reverse)
    right = merge_sort(items[middle:], key, reverse)
 
    merged = []
    i = 0
    j = 0
    while i < len(left) and j < len(right):
        if should_move_after(key(left[i]), key(right[j]), reverse):
            merged.append(right[j])
            j += 1
        else:
            merged.append(left[i])
            i += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged
 
 
SORT_ALGORITHMS = {"merge": merge_sort, "insertion": insertion_sort}
 
 
class Student:
    def __init__(self, name, subjects=DEFAULT_SUBJECTS):
        self.name = clean_name(name)
        self.grades = {}
        for subject in subjects:
            self.grades[subject] = []
 
    def add_grade(self, subject, grade):
        self.add_grades(subject, [grade])
 
    def add_grades(self, subject, grades):
        if isinstance(grades, (str, bytes)):
            grades = [grades]
        subject = find_subject(self.grades, subject)
        checked = []
        for g in grades:
            checked.append(parse_grade(g))
        self.grades[subject].extend(checked)
 
    def set_grades(self, subject, grades):
        if isinstance(grades, (str, bytes)):
            grades = [grades]
        subject = find_subject(self.grades, subject)
        checked = []
        for g in grades:
            checked.append(parse_grade(g))
        self.grades[subject] = checked
 
    def average(self, subject=None):
        if subject is None:
            values = []
            for grade_list in self.grades.values():
                values.extend(grade_list)
        else:
            values = self.grades[find_subject(self.grades, subject)]
 
        if len(values) == 0:
            return 0.0
        return sum(values) / len(values)
 
    def details(self):
        lines = [self.name, "-" * 40]
        for subject, grade_list in self.grades.items():
            if len(grade_list) == 0:
                lines.append(subject.ljust(10) + " no grades")
            else:
                shown = ", ".join(f"{g:g}" for g in grade_list)
                lines.append(f"{subject.ljust(10)} {shown}  (avg {self.average(subject):.2f})")
        lines.append(f"Overall average: {self.average():.2f}")
        return "\n".join(lines)
 
    def print_details(self):
        print(self.details())
 
    def __repr__(self):
        return f"Student({self.name!r}, average={self.average():.2f})"
 
 
class Gradebook:
    def __init__(self, subjects=DEFAULT_SUBJECTS):
        self.subjects = tuple(subjects)
        self.students = {}
 
    def make_key(self, name):
        return clean_name(name).lower()
 
    def lookup_key(self, name):
        try:
            return self.make_key(name)
        except InvalidNameError:
            raise StudentNotFoundError(f"No student named {name!r} was found.") from None
 
    def __len__(self):
        return len(self.students)
 
    def __iter__(self):
        return iter(self.students.values())
 
    def __contains__(self, name):
        try:
            return self.make_key(name) in self.students
        except InvalidNameError:
            return False
 
    def add_student(self, name, grades=None):
        student = Student(name, self.subjects)
        key = student.name.lower()
        if key in self.students:
            raise DuplicateStudentError(
                f"A student named {student.name!r} already exists. "
                "Try a different name, e.g. 'Sam Lee (2)'.")
        if grades:
            for subject, values in grades.items():
                student.add_grades(subject, values)
 
        self.students[key] = student
        return student
 
    def remove_student(self, name):
        key = self.lookup_key(name)
        if key not in self.students:
            raise StudentNotFoundError(f"No student named {name.strip()!r} was found.")
        return self.students.pop(key)
 
    def find_student(self, name):
        key = self.lookup_key(name)
        if key not in self.students:
            raise StudentNotFoundError(f"No student named {name.strip()!r} was found.")
        return self.students[key]
 
    def search_students(self, query):
        text = " ".join(str(query).split()).lower()
        if text == "":
            return []
        matches = []
        for student in self:
            if text in student.name.lower():
                matches.append(student)
        return matches
 
    def binary_search_by_name(self, name):
        wanted = self.lookup_key(name)
        ordered = self.sorted_students("name")
        low = 0
        high = len(ordered) - 1
        while low <= high:
            mid = (low + high) // 2
            current = ordered[mid].name.lower()
            if current == wanted:
                return ordered[mid]
            elif current < wanted:
                low = mid + 1
            else:
                high = mid - 1
        raise StudentNotFoundError(f"No student named {name.strip()!r} was found.")
 
    def sorted_students(self, by="name", reverse=False, algorithm="merge"):
        choice = str(by).strip().lower()
        if choice == "name":
            key = lambda s: s.name.lower()
        elif choice == "average" or choice == "avg":
            key = lambda s: s.average()
        else:
            subject = find_subject(self.subjects, by)
            key = lambda s: s.average(subject)
 
        algorithm = str(algorithm).strip().lower()
        if algorithm not in SORT_ALGORITHMS:
            raise InvalidOptionError(
                f"Unknown sort algorithm {algorithm!r}. Choose from: {', '.join(SORT_ALGORITHMS)}.")
        return SORT_ALGORITHMS[algorithm](list(self), key, reverse)
 
    def subject_grades(self, subject):
        subject = find_subject(self.subjects, subject)
        rows = []
        for student in self:
            rows.append((student, list(student.grades[subject])))
        return rows
 
    def subject_extremes(self, subject):
        subject = find_subject(self.subjects, subject)
        graded = []
        for student in self:
            if len(student.grades[subject]) > 0:
                graded.append(student)
        if len(graded) == 0:
            return None
        best = graded[0]
        worst = graded[0]
        for student in graded:
            if student.average(subject) > best.average(subject):
                best = student
            if student.average(subject) < worst.average(subject):
                worst = student
        return best, worst
 
 
def format_table(students, subjects):
    if len(students) == 0:
        return "  (no students)"
 
    name_width = len("Name")
    for s in students:
        name_width = max(name_width, len(s.name))
    col = 8
    for sub in subjects:
        col = max(col, len(sub))
 
    header = "Name".ljust(name_width) + " | "
    for sub in subjects:
        header += sub.rjust(col) + " | "
    header += "Average".rjust(col)
    line = "-" * len(header)
 
    rows = [line, header, line]
    for s in students:
        row = s.name.ljust(name_width) + " | "
        for sub in subjects:
            if len(s.grades[sub]) == 0:
                row += "-".rjust(col) + " | "
            else:
                row += f"{s.average(sub):.2f}".rjust(col) + " | "
        row += f"{s.average():.2f}".rjust(col)
        rows.append(row)
    rows.append(line)
    return "\n".join(rows)
 
 
MENU = """
=== Grade Manager ===
1. Add a student
2. Add or replace a student's grades
3. Remove a student
4. Search for a student
5. View all students (sorted)
6. View all grades for a subject
0. Quit
"""
 
 
class GradeApp:
    def __init__(self, gradebook=None):
        if gradebook is None:
            gradebook = Gradebook()
        self.book = gradebook
        self.actions = {
            "1": self.add_student,
            "2": self.update_grades,
            "3": self.remove_student,
            "4": self.search,
            "5": self.view_sorted,
            "6": self.view_subject,
        }
 
    def ask_grades(self, label):
        while True:
            text = input(f"  {label} grades (0-100, separated by spaces; Enter to skip): ").strip()
            if text == "":
                return []
            try:
                grades = []
                for token in text.replace(",", " ").split():
                    grades.append(parse_grade(token))
                return grades
            except InvalidGradeError as error:
                print(f"  Invalid grade: {error}")
 
    def ask_subject(self):
        print("Subjects: " + ", ".join(self.book.subjects))
        while True:
            text = input("Subject (Enter to cancel): ").strip()
            if text == "":
                return None
            try:
                return find_subject(self.book.subjects, text)
            except InvalidSubjectError as error:
                print(f"  {error}")
 
    def add_student(self):
        name = clean_name(input("New student's name: "))
 
        if name in self.book:
            raise DuplicateStudentError(f"A student named {name!r} already exists.")
        grades = {}
        for subject in self.book.subjects:
            grades[subject] = self.ask_grades(subject)
        self.book.add_student(name, grades)
        print(f"  Added {name}.")
 
    def update_grades(self):
        student = self.book.find_student(input("Student name: "))
        student.print_details()
        subject = self.ask_subject()
        if subject is None:
            print("  Cancelled.")
            return
        mode = input("  (a)dd grades or (r)eplace all grades? ").strip().lower()
        if mode != "a" and mode != "r":
            raise InvalidOptionError("Please answer 'a' or 'r'.")
        grades = self.ask_grades(subject)
        if len(grades) == 0:
            print("  No grades entered, nothing changed.")
            return
        if mode == "a":
            student.add_grades(subject, grades)
        else:
            student.set_grades(subject, grades)
        print(f"  Updated {student.name}'s {subject} grades.")
        student.print_details()
 
    def remove_student(self):
        removed = self.book.remove_student(input("Student to remove: "))
        print(f"  Removed {removed.name}.")
 
    def search(self):
        query = input("Search by name: ")
 
        try:
            self.book.find_student(query).print_details()
            return
        except StudentNotFoundError:
            pass
        matches = self.book.search_students(query)
        if len(matches) == 0:
            raise StudentNotFoundError(f"No student matching {query.strip()!r} was found.")
        print(f"  {len(matches)} partial match(es):")
        print(format_table(matches, self.book.subjects))
 
    def view_sorted(self):
        by = input("Sort by name, average, or a subject [name]: ").strip()
        if by == "":
            by = "name"
        order = input("  (a)scending or (d)escending [a]: ").strip().lower()
        if order == "":
            order = "a"
        if order != "a" and order != "d":
            raise InvalidOptionError("Please answer 'a' or 'd'.")
        algorithm = input("  Algorithm: merge or insertion [merge]: ").strip()
        if algorithm == "":
            algorithm = "merge"
        students = self.book.sorted_students(by, order == "d", algorithm)
        print(format_table(students, self.book.subjects))
 
    def view_subject(self):
        subject = self.ask_subject()
        if subject is None:
            return
        print(f"\nAll {subject} grades")
        print("-" * 40)
        rows = self.book.subject_grades(subject)
        if len(rows) == 0:
            print("  (no students)")
        for student, grades in rows:
            if len(grades) == 0:
                shown = "no grades"
            else:
                shown = ", ".join(f"{g:g}" for g in grades)
            print(student.name.ljust(20) + " " + shown)
        extremes = self.book.subject_extremes(subject)
        if extremes is not None:
            best, worst = extremes
            print(f"Highest average: {best.name} ({best.average(subject):.2f})")
            print(f"Lowest average:  {worst.name} ({worst.average(subject):.2f})")
 
    def run(self):
        try:
            while True:
                print(MENU)
                choice = input("Choose an option: ").strip()
                if choice == "0":
                    break
                action = self.actions.get(choice)
                if action is None:
                    print("  Invalid option, please enter a number from the menu.")
                    continue
                try:
                    action()
                except GradingError as error:
 
                    print(f"  Error: {error}")
        except (EOFError, KeyboardInterrupt):
            print()
        print("Goodbye!")
 
 
def main():
    GradeApp().run()
 
 
if __name__ == "__main__":
    main()
