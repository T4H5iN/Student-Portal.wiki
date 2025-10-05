# React Native Coding Standard

## General Principles

* Write clean, readable, and maintainable code
* Follow DRY (Don't Repeat Yourself) principle
* Keep functions and components small and focused

##  Code Styling

### Indentation

* Indent code with 2 spaces. No trailing spaces or mixed tabs.

```js
const fetchStudentData = async (studentId) => {
  if (!studentId) {
    return null;
  }

  try {
    const response = await api.getStudent(studentId);
    return response.data;
  } catch (error) {
    console.error('Error fetching student data:', error);
    return null;
  }
};

```

### Comments

* Add comments only for complex logic, not for obvious code.

```js
// Calculate GPA weighted by credit hours for all courses
const calculateGPA = (courses) => {
  if (!courses || courses.length === 0) {
    return 0;
  }

  const totalWeightedPoints = courses.reduce((sum, course) => {
    return sum + course.gradePoint * course.creditHours;
  }, 0);

  const totalCredits = courses.reduce((sum, course) => sum + course.creditHours, 0);

  return totalCredits ? totalWeightedPoints / totalCredits : 0;
};

```

### Variable Naming

* Use `const` by default
 ```js
 const userName = 'Mdti';
 const userList = [];
 ```

* Use `let` when reassignment is needed
 ```js
 let counter = 0;
 counter++;
 ```

* Never use `var`

### String Handling

* Use template literals
```js
const greeting = `Hello, ${userName}!`;
```

* Dont use string concatenation
```js
const greeting = 'Hello, ' + userName + '!';
```

##  Naming Conventions

###  File Naming

* **Components:** `PascalCase` (e.g., `UserProfile.js`, `HomeScreen.js`)

* **Utilities/Helpers:** `camelCase` (e.g., `apiHelper.js`, `dateUtils.js`)

* **Constants:** `camelCase` file, `UPPER_SNAKE_CASE` variables (e.g., `colors.js` containing `PRIMARY_COLOR`)

* **Folders:** `lowercase` or `kebab-case` (e.g., `components`, `user-profile`)

## Styling Standards

### Stylesheet Usage

* Always use StyleSheet.create()

```js
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
});
```

* Never use plain objects

```js
const styles = {
  container: {
    flex: 1,
  },
};
```

### Inline Styles

* Use inline styles only for dynamic values

```js
<View style={[styles.box, { width: dynamicWidth }]} />
```

* Dont Use inline styles for static values

```js
<View style={{ padding: 16, backgroundColor: '#fff' }} />
```

## Folder Structure

```text
student-portal/
│
├── App.js                # Main app starter
├── index.js              # Entry point
├── .env                  # For environment variables
├── src/
│   ├── assets/           # Images, fonts, icons
│   ├── components/       # Reusable UI components (Button, Card, etc.)
│   ├── screens/          # Major screens (LoginScreen, DashboardScreen, etc.)
│   ├── navigations/      # React Navigation config
│   ├── styles/           # Common styles and theming
│   ├── utils/            # Utility functions, constants
│   └── api/              # API calls if needed
│
└── package.json
```