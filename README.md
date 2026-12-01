# GitHub Users Web Page

## 📌 About the Project

The **GitHub Users Web Page** is a simple web application that fetches GitHub user information using the GitHub REST API and displays it dynamically on a webpage.

It uses JavaScript's `async/await` and `fetch()` to retrieve user data and dynamically creates user cards containing their profile pictures, usernames, and GitHub profile links.

## 🚀 Features

- Fetches GitHub users using the GitHub REST API.
- Displays GitHub profile pictures.
- Shows GitHub usernames.
- Provides a **Visit Profile** link for each user.
- Dynamically creates user cards using JavaScript DOM manipulation.
- Handles API errors using `try...catch`.
- Uses asynchronous JavaScript with `async/await`.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Fetch API
- GitHub REST API
- DOM Manipulation
- Async/Await

## 🔗 API Used

GitHub Users API:

https://api.github.com/users

This API provides information about GitHub users, including:
- Username (`login`)
- Profile picture (`avatar_url`)
- GitHub profile URL (`html_url`)

## ⚙️ How It Works

1. The `fetch()` method sends a request to the GitHub Users API.
2. `async/await` handles the asynchronous API request.
3. The response is converted into JSON format.
4. A loop iterates through the fetched user data.
5. JavaScript dynamically creates HTML elements for each user.
6. Each user card displays their avatar, username, and profile link.
7. Error handling is implemented using `try...catch`.

## 📂 Project Structure

```text
GitHub-Users/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Make sure all files are properly linked.
4. Open `index.html` in your browser.
5. The webpage will automatically fetch and display GitHub users.

## 📚 What I Learned

- Working with APIs in JavaScript.
- Understanding `fetch()` and HTTP responses.
- Using `async/await`.
- Handling errors with `try...catch`.
- Converting API responses into JSON.
- Creating HTML elements dynamically.
- Using DOM manipulation to display API data.

## 👨‍💻 Author

**Suraj Kumar Singh**

- GitHub: [SurajKumarSingh111222](https://github.com/SurajKumarSingh111222)
- LinkedIn: [Suraj Kumar Singh](https://linkedin.com/in/surajkumarsingh1/)

---

⭐ If you like this project, feel free to star the repository!
