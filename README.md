Student Management System (React App)
This is a basic Student Management System built with React. 
It allows users to view a list of students and add new students with their respective details (name, age, and marks).

 **Features**
View a list of students

Add a new student to the list

Uses React useState for state management

Components organized for clarity and scalability
**src/│**
├── App.js               # Main application component
├── StudentList.js       # Displays the list of students
├── AddStudentForm.js    # Form component to add a new student

**App.js**

Maintains the list of students in the state using useState.

Provides a function addStudent to add a new student with a unique ID.

Renders:

<AddStudentForm />: to add new students.

<StudentList />: to display the list of current students.

**Dependencies**
React (via Create React App)

JavaScript (ES6+)

**Future Enhancements**
Edit and delete functionality for student entries

Validation for input fields

Persist data using local storage or a backend
