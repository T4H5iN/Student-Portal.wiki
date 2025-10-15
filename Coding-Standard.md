# React Native Coding Standard

## Author

`Md Tahsinul Islam (TI)` `MD. Rasheduzzaman Imran (RI)` `Akib Mahmud Pious (PM)`

## General Principles

* Write clean, readable, and maintainable code
* Keep functions and components small and focused
* Keep styles at the bottom of the component file
* Group related styles together
* Use meaningful style names

##  Code Styling

### Indentation

* Indent code with 2 spaces. No trailing spaces or mixed tabs.

```js
function hello (name) {
  console.log('hi', name)
}
```

* Add a space after keywords.

```js
if (condition) { ... }
```

* Add a space before a function declaration's parentheses.

```js
function name (arg) { ... }
```

* Infix operators must be spaced.

```js
const x = 2
```

* Commas should have a space after them.

```js
const list = [1, 2, 3, 4]
```

* Keep else statements on the same line as their curly braces.

```js
if (condition) {
  // ...
} else {
  // ...
}
```

* Add spaces inside single line blocks.

```js
function foo () { return true }
```

* Avoid using multiple blank lines.

```js
const value = 'hello world'


console.log(value)
```

* Use two blank lines to surround top-level functions and imports. Use one blank line between methods.

```js
import React from 'react'


const StudentProfile = () => {
  const [student, setStudent] = useState(null)

  const fetchStudent = async () => {
    // implementation
  }

  return <View>...</View>
}


export default StudentProfile
```

* Add space between colon and value in key value pairs.

```js
const obj = { 'key': 'value' } 
```

* No spaces inside parentheses.

```js
getName(name)
```

### Comments

* Use spaces inside comments.

```js
// comment
/* comment */
```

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

* Write docstrings for all public functions and complex logic:

```js
/**
 * Fetches student enrollment data from the API
 * @param {string} studentId - The student's unique identifier
 * @param {string} semester - The semester code (e.g., 'Fall2025')
 * @returns {Promise<Object>} Enrollment data including courses and grades
 */
const fetchEnrollment = async (studentId, semester) => {
  // implementation
}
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

* Use single quotes for strings except to avoid escaping

```js
console.log('hello there')

// Avoid escaping
$("<div class='box'>") 
```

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

* Function naming should be in `camelCase`.

* Class naming should be in `PascalCase`.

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

## JavaScript Best Practices

### Arrow Functions

* Use arrow functions for callbacks

```js
const handlePress = () => {
  console.log('Pressed');
};
```

* Implicit return for simple functions

```js
const getFullName = (first, last) => `${first} ${last}`;
```

### Array Methods

* Use map, filter, reduce instead of loops

```js
const userNames = users.map(user => user.name);
const activeUsers = users.filter(user => user.isActive);
```

* Never use traditional for loops when array methods work

```js
for (let i = 0; i < users.length; i++) {
  names.push(users[i].name);
}
```

## React Native Best Practices

* Use FlatList for long lists

```js
<FlatList
  data={items}
  renderItem={({ item }) => <ItemCard item={item} />}
  keyExtractor={item => item.id}
/>
```

* Dont use ScrollView with map for long lists

```js
<ScrollView>
  {items.map(item => <ItemCard key={item.id} item={item} />)}
</ScrollView>
```

### Platform-Specific Code

* Use Platform module for platform-specific code

```js
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === 'ios' ? 20 : 0,
  },
});
```

* Use `Platform.select` for multiple values

```js
const padding = Platform.select({
  ios: 20,
  android: 10,
  default: 0,
});
```

## Git Commit Standards

* Write clear, descriptive commit messages
* Start with a verb: `Add`, `Fix`, `Update`, `Remove`, `Refactor`

Examples:

`Add user authentication flow`

`Fix navigation bug on Android`

`Update profile screen UI`

`Remove deprecated API calls`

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