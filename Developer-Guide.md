This file is a resource for developers who want to understand the project structure and contribute to this project.


# File Structure

This section provides an overview of the file structure of the GreenThumb API project. Understanding the organization of files and directories is essential for developers who wish to contribute to the project.


***

## Directory Structure

<div class="code-container">
<pre id="code-to-copy">
communi-craft/
├── node_modules/              # Contains Node.js modules installed via npm
├── src/                       # Main source code directory
│   ├── controllers/           # Contains Express.js controller files
│   ├── models/                # Holds Sequelize ORM model files
│   ├── routes/                # Houses Express.js route files
│   ├── middlewares/           # Custom middleware functions for error handling, authentication, etc.
│   ├── config/                # Configuration files for CORS, Helmet, and other middleware
│   ├── util/                  # Utility files containing common functions and services
│   └── app.js                 # Entry point of the application - The main driver
├── auth-react-sample/         # A React module for obtaining access tokens from third-party services during development
├── .env                       # Environment variables file for configuration
├── package.json               # Node.js project dependencies and metadata
└── README.md                  # Project README file
</pre>
<button class="copy-button" onclick="copyToClipboard()">Copy</button>
</div>

<script>
function copyToClipboard() {
    const code = document.getElementById("code-to-copy").innerText;
    navigator.clipboard.writeText(code).then(function() {
        alert("Copied to clipboard!");
    }, function(err) {
        console.error("Could not copy text: ", err);
    });
}
</script>

<style>
.code-container {
    position: relative;
    display: inline-block;
    margin-top: 10px;
}

.copy-button {
    position: absolute;
    right: 0;
    top: 0;
    background-color: #4CAF50;
    color: white;
    border: none;
    padding: 5px 10px;
    cursor: pointer;
    font-size: 12px;
    border-radius: 4px;
}
</style>