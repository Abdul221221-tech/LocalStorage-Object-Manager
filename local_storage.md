# Local Storage Object Manager

A simple JavaScript project that demonstrates how to store, retrieve, and delete object data using the browser's Local Storage API.

## Features

* Store a JavaScript object in Local Storage
* Retrieve and display stored data
* Delete stored data
* Learn JSON.stringify() and JSON.parse()
* Beginner-friendly project for learning Web Storage APIs

---

## Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* Browser Local Storage

---

## Project Structure

```
project-folder/
│
├── index.html
└── README.md
```

---

## Student Object Used

```javascript
const student = {
    name: "Abdul Waheed",
    rollNo: "CSE2024001",
    age: 21,
    gender: "Male",
    course: "B.Tech CSE (AI & ML)",
    semester: 5,
    cgpa: 8.2,
    college: "Lamrin Tech Skills University"
};
```

---

## How It Works

### 1. Add Data

When the **Add Data** button is clicked:

```javascript
localStorage.setItem("object", JSON.stringify(student));
```

The JavaScript object is converted into a JSON string and stored inside Local Storage.

Stored as:

```
Key: object

Value:
{
  "name":"Abdul Waheed",
  "rollNo":"CSE2024001",
  ...
}
```

---

### 2. Get Data

When the **Get Data** button is clicked:

```javascript
const retrieved =
JSON.parse(localStorage.getItem("object"));
```

The stored JSON string is retrieved from Local Storage and converted back into a JavaScript object.

Output can be viewed in the browser console.

Example:

```javascript
{
  name: "Abdul Waheed",
  rollNo: "CSE2024001",
  age: 21,
  gender: "Male",
  course: "B.Tech CSE (AI & ML)",
  semester: 5,
  cgpa: 8.2,
  college: "Lamrin Tech Skills University"
}
```

---

### 3. Delete Data

When the **Delete Data** button is clicked:

```javascript
localStorage.removeItem("object");
```

The stored object is removed from Local Storage.

---

## How to Run the Project

### Method 1: Open Directly

1. Download or clone the repository.
2. Open the project folder.
3. Double-click `index.html`.
4. The project will open in your browser.

---

### Method 2: Using VS Code

1. Open the project in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click on `index.html`.
4. Click **Open with Live Server**.

---

## How to View Results

### Open Browser Console

1. Open the project in your browser.
2. Press **F12**.
3. Click the **Console** tab.

You will see the retrieved object printed when clicking the **Get Data** button.

---

## How to Check Local Storage

### Chrome Browser

1. Press **F12**.
2. Open the **Application** tab.
3. Expand **Local Storage**.
4. Select your website.
5. View stored key-value pairs.

Example:

| Key    | Value                                             |
| ------ | ------------------------------------------------- |
| object | {"name":"Abdul Waheed","rollNo":"CSE2024001",...} |

---

## Concepts Learned

* Local Storage API
* JSON.stringify()
* JSON.parse()
* Event Listeners
* DOM Manipulation
* JavaScript Objects
* Browser Developer Tools

---

## Future Improvements

* Add multiple students
* Edit stored data
* Display data on the webpage instead of the console
* Store an array of students
* Create a complete CRUD application
* Add form-based input

---

## Author

Abdul Waheed

B.Tech CSE (AI & ML)

Lamrin Tech Skills University
