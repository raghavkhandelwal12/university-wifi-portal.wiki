# Student Wi-Fi Portal

In this project, I will develop a **Student Login System** that allows students to access the internet while enforcing certain restrictions. The system will utilize **data types, variables, operators, control flow, loops, print and input functions, functions, and local and global scope** to ensure smooth functionality. During admission, students will enter their **unique details**, based on which a **unique code and password** will be generated. To maintain security and compliance, the system will **restrict access to illegal content** on the internet. Upon startup, a **welcome message with the college name** will be displayed. Additionally, all student data will be **automatically saved in JSON format**, ensuring proper record-keeping. The system will also verify whether a student belongs to a specific department such as **BCA, CSE, BBA, BCom, or others** before granting access.

### Step-by-Step Tasks for Student Wifi Portal with Enhanced Optimization and Best Practices

- [ ]  **1️⃣ Understanding the Problem & Best Practices**
- **Learn:** Break down a problem, use constants, and write clean, reusable code.
- **Task:** Analyze the requirements and identify user inputs (student details), system outputs (login credentials), and access restrictions.
- **Best Practice:** Define constants for static values to prevent code duplication (e.g., `COLLEGE_NAME`, `DEPARTMENTS`, and `BLOCKED_SITES`).

---

- [ ]  **2️⃣ Choosing the Right Data Types**
- **Learn:** Strings, Integers, Floats, Lists, Tuples, Sets, Booleans, and Dictionaries.
- **Task:** Use **tuples** for fixed data (departments), **sets** for unique values (blocked websites), **dictionaries** for structured data (storing student details).
- **Best Practice:** Use **lists** or **sets** where dynamic data is involved, **tuples** for fixed values, and **dictionaries** to store multiple related properties of an entity.

---

- [ ]  **3️⃣ Using Constants Instead of Hardcoded Labels**
- **Learn:** How to use constants to make code more maintainable and readable.
- **Task:** Replace hardcoded labels like `"BCA"` and `"CSE"` with constants like `DEPARTMENTS = ("BCA", "CSE", "BBA", "BCom", "Others")`.
- **Best Practice:** Constants should be **in uppercase**, and only values that remain unchanged throughout the program should be defined as constants.

---

- [ ]  **4️⃣ Taking User Input for Registration**
- **Learn:** Using `input()` function to take dynamic user input and validating it.
- **Task:** Collect user details such as name, department, and admission year.
- **Best Practice:** Validate input for correctness (e.g., check if department matches allowed values), handle invalid input gracefully with `try-except`.

---

- [ ]  **5️⃣ Using Functions for Code Reusability**
- **Learn:** Functions allow reusability, modularity, and separation of concerns.
- **Task:** Create functions for user input, generating credentials, and validating login attempts.
- **Best Practice:** Each function should do **one task only**, and avoid duplication by centralizing logic into reusable functions.

---

- [ ]  **6️⃣ Storing User Data in a Dictionary (Data Structuring)**
- **Learn:** Efficient data structuring with dictionaries to store student details.
- **Task:** Use a dictionary to store the user's personal information and login credentials (`name`, `department`, `admission_year`, etc.).
- **Best Practice:** **Group related information** together using a dictionary, and avoid using multiple variables for each piece of information.

---

- [ ]  **7️⃣ Generating a Unique Code Dynamically**
- **Learn:** String formatting and concatenation to create dynamic, unique identifiers.
- **Task:** Implement code to generate a unique student code (e.g., `Dept + Year + Random ID`).
- **Best Practice:** Use **f-strings** or string **formatting** for cleaner and readable code.

---

- [ ]  **8️⃣ Creating Secure Passwords Using Random Module**
- **Learn:** The `random` module helps in generating secure passwords.
- **Task:** Generate a secure password using a combination of characters (letters, numbers, special characters).
- **Best Practice:** Use **separate functions** for generating random passwords, and define **password rules** in constants (e.g., length, character types).

---

- [ ]  **9️⃣ Storing Data in JSON Format (File Handling Basics)**
- **Learn:** File handling with the JSON module for saving and reading data.
- **Task:** Store student registration data (name, department, code, etc.) in a JSON file.
- **Best Practice:** Use **separate functions** for saving and loading JSON data, and always ensure file operations are performed in a safe context (e.g., `with open()`).

---

- [ ]  **🔟 Loading Student Data for Login (Verifying Credentials)**
- **Learn:** Reading from files and searching for specific data within a list or dictionary.
- **Task:** Implement logic to retrieve student data from the JSON file for login verification.
- **Best Practice:** Implement **error handling** (try-except) when the data is not found, and ensure the search logic is optimized using dictionary lookups.

---

- [ ]  **1️⃣1️⃣ Implementing Login System with Loops and Conditions**
- **Learn:** Using loops (`while` loops) and conditions (`if-else`) for retries and validation.
- **Task:** Allow multiple login attempts and show feedback if the credentials are wrong.
- **Best Practice:** Keep track of **login attempts** with a counter variable and limit the number of attempts to avoid brute-force attacks.

---

- [ ]  **1️⃣2️⃣ Restricting Access to Illegal Websites (Using Sets for Efficiency)**
- **Learn:** The set data type allows for fast membership checks.
- **Task:** Implement a mechanism that prevents access to blocked sites by checking the requested URLs against a **set** of illegal sites.
- **Best Practice:** **Sets** provide **constant time** complexity (`O(1)`) for lookups, making them ideal for this scenario compared to **lists**.

---

- [ ]  **1️⃣3️⃣ Checking Department Validity with Tuples**
- **Learn:** Using tuples for fixed data, and the `in` operator to check if an item exists in the tuple.
- **Task:** Validate if the student’s department exists in the predefined `DEPARTMENTS` tuple.
- **Best Practice:** Tuples are **immutable**, making them the right choice for fixed data like department names, and they also make lookup faster than lists.

---

- [ ]  **1️⃣4️⃣ Using Lambda Functions for Quick Validations**
- **Learn:** Lambda functions allow concise definitions of small functions for one-liner operations.
- **Task:** Use a lambda function to check if a department is valid in one line.
- **Best Practice:** Use **lambda functions** for simple operations that don't require a full function body, e.g., for department validation.

---

- [ ]  **1️⃣5️⃣ Implementing Global & Local Variables**
- **Learn:** The concept of variable scope (local vs global).
- **Task:** Use global variables like `LOGIN_ATTEMPTS` for tracking the number of login tries, but **minimize** their usage by relying on **local variables** in functions.
- **Best Practice:** Avoid using global variables unless absolutely necessary. Use **local scope** wherever possible to reduce side-effects.

---

- [ ]  **1️⃣6️⃣ Auto-Saving Data to JSON After Every Action**
- **Learn:** Appending data to files and ensuring that changes are saved automatically.
- **Task:** Update the student’s registration data in the JSON file each time a new student is registered.
- **Best Practice:** Use the `with open()` context manager for file operations to ensure **automatic closure** and handle exceptions during file access.

---

- [ ]  **1️⃣7️⃣ Providing a Welcome Message with College Name**
- **Learn:** String formatting to create personalized messages.
- **Task:** Upon successful login, display a message welcoming the student with their name and the college name.
- **Best Practice:** Use a constant for the **college name** (`COLLEGE_NAME`), and ensure the welcome message is dynamic based on user input.

---

- [ ]  **1️⃣8️⃣ Enhancing Security Using Password Hashing (Best Practice)**
- **Learn:** How to hash passwords using `hashlib` or other libraries to store them securely.
- **Task:** Implement **password hashing** to store encrypted passwords rather than plain-text ones.
- **Best Practice:** **Never store passwords as plain text!** Use hashing algorithms like SHA-256 or bcrypt for securely storing passwords.

---

- [ ]  **1️⃣9️⃣ Testing the System with Edge Cases**
- **Learn:** Techniques for testing, handling edge cases, and debugging.
- **Task:** Test the system for various scenarios: invalid login attempts, duplicate users, missing data, and incorrect input.
- **Best Practice:** Use **try-except blocks** for error handling, and always validate inputs with **regular expressions** or custom validation functions.

---

- [ ]  **2️⃣0️⃣ Optimizing Code & Adding More Features**
- **Learn:** Code refactoring, efficiency improvements, and scalability.
- **Task:** Refactor redundant code into reusable functions and optimize performance by removing bottlenecks.
- **Best Practice:** Use **functions**, **lambda expressions**, and **list comprehensions** for clean and optimized code. Consider performance improvements when adding new features (e.g., password reset, user profile management).

---

### **📌 What You Will Learn by Completing This Project**

✔️ All Python **data types** (strings, lists, tuples, sets, dictionaries, booleans).

✔️ **Functions** and **lambda functions** for reusable code.

✔️ **Using constants** for best practices (avoiding hardcoded labels).

✔️ **JSON file handling** (saving and retrieving student data).

✔️ **Password security** with hashing.

✔️ **Control flow** (`if-else`, `while` loops, input validation).

✔️ **Optimized membership checks** (using sets instead of lists).

✔️ **Handling errors** using `try-except`.