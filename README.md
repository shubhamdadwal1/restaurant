# 🍽️ Simple Restaurant Website

![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactive-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## 📌 Project Overview

The Simple Restaurant Website is a web development project built using HTML, CSS, and JavaScript.

The project provides a foundation for a restaurant website where customers can explore restaurant information, view food offerings, and interact with the website through a browser.

Docker is included in the repository to support containerization and deployment practice.

This project demonstrates frontend development, static website hosting, Docker image creation, and basic DevOps concepts.

## 🎯 Project Objectives

- Build a restaurant website using HTML.
- Style the website using CSS.
- Add interactive functionality using JavaScript.
- Organize frontend code into separate files.
- Package the website using Docker.
- Learn how to build and run Docker containers.
- Practice Git and GitHub version control.
- Understand the basics of web application deployment.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Defines the structure of the website |
| CSS3 | Provides styling, layout, and responsive design |
| JavaScript | Adds interactive functionality |
| Docker | Packages the website into a container image |
| Git | Tracks changes to the project |
| GitHub | Hosts the source code |

## 📂 Project Structure

```text
simple-restaurant-project/
│
├── dockerfile
├── index.html
├── js.js
├── style.css
└── README.md
```

### File Descriptions

- **`index.html`** — Contains the structure and content of the restaurant website.
- **`style.css`** — Defines the website's appearance, layout, and styling.
- **`js.js`** — Contains JavaScript for interactive website functionality.
- **`dockerfile`** — Defines instructions for building the website's Docker image.
- **`README.md`** — Documents the project and explains how to run it.

## 💻 Features

The project can serve as a foundation for the following restaurant website features:

- Restaurant landing page
- Food menu presentation
- Restaurant information
- Attractive page layout
- Interactive elements using JavaScript
- Custom styling using CSS
- Docker-based deployment

**Note:** The exact features depend on the implementation in `index.html`, `style.css`, and `js.js`.

## 🚀 Getting Started

### Prerequisites

Install the following tools:

- A web browser
- Visual Studio Code or another code editor
- Git
- Docker Desktop or Docker Engine, for containerization

Verify Git and Docker:

```bash
git --version
docker --version
```

## 📥 Step 1: Clone the Repository

```bash
git clone https://github.com/shubhamdadwal1/simple-restaurant-project.git
```

Navigate to the project directory:

```bash
cd simple-restaurant-project
```

## 🌐 Step 2: Run the Website Locally

Open `index.html` directly in your browser.

Alternatively, open the project in Visual Studio Code and use the Live Server extension if you have it installed.

The website should open in your browser.

## 🐳 Step 3: Build the Docker Image

The repository contains a file named `dockerfile`.

Build the image:

```bash
docker build -t simple-restaurant -f dockerfile .
```

Check the generated image:

```bash
docker images
```

> Docker build instructions depend on the contents of your Dockerfile. The command above explicitly specifies the lowercase filename used in this repository.

## ▶️ Step 4: Run the Docker Container

The following example assumes your Dockerfile configures a web server that listens on port 80 inside the container.

```bash
docker run -d --name restaurant-website -p 8080:80 simple-restaurant
```

Open the website:

```text
http://localhost:8080
```

Check the running container:

```bash
docker ps
```

View the container logs:

```bash
docker logs restaurant-website
```

Stop the container:

```bash
docker stop restaurant-website
```

Remove the container:

```bash
docker rm restaurant-website
```

**Important:** Verify the port configured in your Dockerfile before running the container. If the image does not include a web server, the example port mapping will not serve the website automatically.

## 🔄 Step 5: Update the Project

After making changes to the HTML, CSS, or JavaScript files, rebuild the Docker image:

```bash
docker build -t simple-restaurant -f dockerfile .
```

Remove the previous container if it exists:

```bash
docker rm -f restaurant-website
```

Start a new container:

```bash
docker run -d --name restaurant-website -p 8080:80 simple-restaurant
```

Refresh the browser to view the updated website.

## 🔧 Troubleshooting

### Website Does Not Open

- Confirm that `index.html` exists.
- Check the browser console for JavaScript errors.
- Verify that the CSS and JavaScript file paths are correct.

### Docker Build Fails

Run:

```bash
docker build -t simple-restaurant -f dockerfile .
```

Check the error output and verify the instructions and file paths in the Dockerfile.

### Docker Container Is Not Running

Check all containers:

```bash
docker ps -a
```

Inspect the logs:

```bash
docker logs restaurant-website
```

### Port Is Already in Use

Try a different host port:

```bash
docker run -d --name restaurant-website -p 8081:80 simple-restaurant
```

Then open:

```text
http://localhost:8081
```

This assumes the web server listens on port 80 inside the container.

## 🔐 Best Practices

- Keep HTML, CSS, and JavaScript organized.
- Use meaningful file and variable names.
- Make the website responsive across different screen sizes.
- Test the website in multiple browsers.
- Use Git to track code changes.
- Avoid committing passwords or sensitive information.
- Use a suitable web server when deploying static files with Docker.
- Keep Docker base images updated.

## 📈 Future Improvements

Potential enhancements include:

- Add a restaurant food menu.
- Add food images and pricing.
- Create an online table reservation form.
- Add contact information and opening hours.
- Improve mobile responsiveness.
- Add interactive navigation.
- Integrate an online ordering interface.
- Deploy the website to a cloud hosting platform.
- Automate Docker builds and deployments with a CI/CD pipeline.

These are suggested improvements and are not claims that every feature is already implemented.

## 💼 Skills Demonstrated

- HTML and CSS development
- JavaScript fundamentals
- Frontend project organization
- Docker image creation
- Container management
- Git and GitHub
- Basic web deployment
- Troubleshooting

## 👨‍💻 Author

**Shubham Dadwal**

Cloud Computing | DevOps | Docker | Web Development

GitHub: [@shubhamdadwal1](https://github.com/shubhamdadwal1)

## 🔗 Project Repository

[View Simple Restaurant Project on GitHub](https://github.com/shubhamdadwal1/simple-restaurant-project)

## ⭐ Support

If you find this project useful, consider giving the repository a star!

---

**Built to practice frontend development and Docker containerization.**
