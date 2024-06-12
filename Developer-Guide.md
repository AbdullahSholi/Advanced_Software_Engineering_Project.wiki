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
├── controllers/           # Contains Express.js controller files
├── models/                # Persistance layer
├── middlewares/           # Custom middleware functions for error handling, authentication, etc.
├── views/                  # CLI frontend
├── index.js                 # Entry point of the application - The main driver
├── routes.js                # contain all our project routes(endpoints)
│ 
├── greenthumb.sql/         # our database
│ 
├── .env                       # Environment variables file for configuration
├── .env.sample                # Environment variables for database
│ 
├── package.json               # Node.js project dependencies and metadata
│ 
├── Database_UML_Diagram       # Our Relational Database Entities with it's relations
│ 
├── API-Documentation-Swagger.html   # Our api documentation as web page
│ 
├── Advanced Software Engineering Project.postman_collection.json   # Our api documentation as json file
│ 
├── db-connection.js            # Database Connection & Create tables
│ 
├── db.config.js                # Database Configurations
│ 
├── db.drawio                   # Database Diagram as drawio file
│ 
├── Dockerfile                  # Dockerfile configurations
│ 
├── docker-compose.yml          # Configurations for create docker containers
│ 
├── wait-for-it.sh             # Dependency for mysql connection
│ 
└── README.md                  # Project README file
</pre>
<button class="copy-button" onclick="copyToClipboard()"></button>
</div>


# Contribution Guidelines

We welcome contributions from developers of all skill levels! Whether you're fixing a bug, implementing a new feature, or improving documentation, your contributions are valuable to us. Before you start contributing, please take a moment to review the guidelines below.

## How to Contribute

1. Fork the repository and clone it to your local machine.
2. Create a new branch for your contribution: `git checkout -b feature/new-feature`.
3. Make your changes and ensure they adhere to the project's coding standards.
4. Test your changes locally to ensure they function as expected.
5. Commit your changes: `git commit -m "Add new feature"`.
6. Push your changes to your fork: `git push origin feature/new-feature`.
7. Submit a pull request to the `main` branch of the original repository.

Please provide a clear and descriptive title for your pull request and explain the purpose of your changes in the description. Be prepared to address any feedback or questions from maintainers during the review process.

# GitHub Branching Strategy

Our project follows a Git branching model based on the popular [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The main branches in our repository are:

- **main**: The main development branch where stable and production-ready code resides.
- **abdullah-sholi**: Individual branches created for developing new features. 
- **Rashid-Sawalha**: Individual branches created for developing new features. 
- **shareef-salahat**: Individual branches created for developing new features. 


## Wiki Pages

- [Home](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/wiki): Home page
- [API Documentation](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/wiki/API-Documentation): Explore the API endpoints and usage documentation.
- [Installation](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/wiki/Installation-Guide): Get started with setting up the GreenThumb API on your local machine.
- [Developer Guide](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/wiki/Developer-Guide): Learn about the Repo and how to contribute to the GreenThumb API project.
- [Tools and Technologies Used](https://github.com/AbdullahSholi/Advanced_Software_Engineering_Project/wiki/Tools-and-Technologies): Explore the tools and technologies used in the development of the GreenThumb API.


# Authors

- [Abdullah Sholi](https://github.com/AbdullahSholi)
- [Rashid Sawalha](https://github.com/RashidSawalha)
- [Sharaf Salahat](https://github.com/shareefsalahat443)


Copyright © 2024 GreenThumb. All rights reserved.

