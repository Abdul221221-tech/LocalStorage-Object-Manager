💾 Local Storage Object

A simple HTML, CSS, and JavaScript practice project demonstrating how to store, retrieve, and delete JavaScript objects using browser Local Storage.

This project helped me understand how "localStorage" works with JavaScript objects and why "JSON.stringify()" and "JSON.parse()" are required when working with objects.

---

📌 Project Overview

This web page contains three buttons:

- 🟢 Add Data — Stores a student object in Local Storage.
- 🟣 Get Data — Retrieves the stored object and displays it in the browser console.
- 🔵 Delete Data — Removes the stored object from Local Storage.

The project uses a sample student object containing information such as name, roll number, course, semester, CGPA, and college.

---

🚀 Features

- Store JavaScript objects in Local Storage
- Retrieve stored objects
- Delete stored data
- Convert JavaScript object → JSON using "JSON.stringify()"
- Convert JSON → JavaScript object using "JSON.parse()"
- Handle button clicks using "addEventListener()"
- Simple and responsive centered UI

---

🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage
- JSON

No external libraries or frameworks are required.

---

📂 Project Structure

local-storage-object/
│
├── index.html
└── README.md

---

🧑‍🎓 Sample Object

The project uses a student object similar to:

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

---

🧠 How Local Storage Works

1. Add Data

When the Add Data button is clicked:

localStorage.setItem("object", JSON.stringify(student));

"localStorage" can only store data as strings.

Therefore, the JavaScript object is converted into a JSON string using:

JSON.stringify(student)

The data is then stored with the key:

object

---

2. Get Data

When the Get Data button is clicked:

const retrieved = JSON.parse(localStorage.getItem("object"));
console.log(retrieved);

First, the stored JSON string is retrieved:

localStorage.getItem("object")

Then it is converted back into a JavaScript object:

JSON.parse(...)

Finally, the object is displayed in the browser console.

---

3. Delete Data

When the Delete Data button is clicked:

localStorage.removeItem("object");

This removes the stored item whose key is "object".

---

🔄 Data Flow

JavaScript Object
       ↓
JSON.stringify()
       ↓
JSON String
       ↓
localStorage
       ↓
localStorage.getItem()
       ↓
JSON.parse()
       ↓
JavaScript Object

---

🖥️ How to Run

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/local-storage-object.git

Step 2: Open the Project

cd local-storage-object

Step 3: Run the Project

Open "index.html" directly in your browser.

You can also use VS Code Live Server if you have the Live Server extension installed.

---

🧪 How to Test

Add Data

1. Open the webpage.
2. Click Add Data.
3. Open browser DevTools.
4. Go to Application → Local Storage.
5. Check the stored "object" key.

Get Data

1. Click Get Data.
2. Open the browser console.
3. The student object should appear.

Delete Data

1. Click Delete Data.
2. Check Local Storage again.
3. The "object" key should be removed.

---

📚 Concepts Learned

Through this mini project, I practiced:

- JavaScript Objects
- Local Storage API
- "localStorage.setItem()"
- "localStorage.getItem()"
- "localStorage.removeItem()"
- "JSON.stringify()"
- "JSON.parse()"
- DOM Selection
- "getElementById()"
- Event Listeners
- Arrow Functions
- Browser DevTools

---

⚠️ Important Note

"localStorage" stores data as strings.

Therefore:

localStorage.setItem("object", student);

is not the correct approach for storing a JavaScript object.

Instead, use:

localStorage.setItem("object", JSON.stringify(student));

And when retrieving it:

JSON.parse(localStorage.getItem("object"));

---

🎯 Learning Goal

This project is part of my JavaScript practice journey and focuses on understanding how browser storage works before moving toward more advanced concepts such as:

- Form data storage
- Todo applications with Local Storage
- Persistent state
- CRUD operations
- React state + Local Storage
- Authentication/session storage concepts

---

👨‍💻 Author

Abdul Waheed

B.Tech CSE (AI & ML)
Lamrin Tech Skills University

---

⭐ If You Found This Useful

If this project helped you understand Local Storage, feel free to ⭐ the repository and explore the code.