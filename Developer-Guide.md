This file is a resource for developers who want to understand the project structure and contribute to this project.


# File Structure

![image](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/assets/116581983/9242429b-d38e-4173-90ab-e0ad12650881)

This section provides an overview of the file structure of the GreenThumb API project. Understanding the organization of files and directories is essential for developers who wish to contribute to the project.

***

## Directory Structure

<div class="code-container">
<pre id="code-to-copy">
GreenThumb/
├── node_modules/              # Contains Node.js modules installed via npm
│ 
│ 
├── src/                       # Main source code directory
│   ├── controllers/           # Contains Express.js controller files
│   ├── models/                # Holds Sequelize ORM model files
│   ├── routes/                # Houses Express.js route files
│   ├── middlewares/           # Custom middleware functions for error handling, authentication, etc.
│   ├── config/                # Configuration files for CORS, Helmet, and other middleware
│   ├── util/                  # Utility files containing common functions and services
│   └── app.js                 # Entry point of the application - The main driver
│ 
├── auth-react-sample/         # A React module for obtaining access tokens from third-party services during development
│ 
├── .env                       # Environment variables file for configuration
│ 
├── package.json               # Node.js project dependencies and metadata
│ 
└── README.md                  # Project README file
</pre>
<button class="copy-button" onclick="copyToClipboard()">Copy</button>
</div>



<div class="code-container">
<pre id="code-to-copy">
# Authors

- [Abdullah Sholi](https://github.com/AbdullahSholi)
- [Rashid Sawalha](https://github.com/RashidSawalha)
- [Sharaf Salahat](https://github.com/shareefsalahat443)


Copyright © 2024 GreenThumb. All rights reserved.
</pre>

</div>
