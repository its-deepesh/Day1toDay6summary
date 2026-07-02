# 📚 Internship Learning Journey (Day 1 - Day 5)

## 📌 About

This repository contains my learning from the first five days of my Web Development Internship. I have written these notes in my own words to revise the concepts I learned and to keep track of my progress.

---

# 📅 Day 1 - Introduction to Web Development & HTML Basics

## What I Learned

On the first day, I learned what web development is and how websites work. I understood that every website is made using three main technologies:

- **HTML** for creating the structure of a webpage.
- **CSS** for designing and styling the webpage.
- **JavaScript** for making the webpage interactive.

I also learned the difference between the **frontend** and **backend** of a website.

### Topics Covered

- **Introduction to Web Development**
   
  Web development is the process of creating and maintaining websites and web applications for the internet.
  
- **Frontend vs Backend**
     
  **Frontend**: The frontend is the part of a website that users see and interact with in their browser.  
  **Backend**: The backend is the part of a website that processes data, manages the server and database, and handles the application's logic behind the scenes.
  
- **Client and Server**
  
  **Client**: The client is the user's device or browser that sends requests to access a website or web application.  
  **Server**: The server is a computer that receives client requests, processes them, and sends the required data or web pages back to the client.
  
- **How Websites Work**

  When a user enters a website's URL in a browser, the browser sends a request to a server. The server processes the request and returns the required files (HTML, CSS, JavaScript, images, etc.), which the browser displays as a webpage.
  
### What I Practiced

- Created my first HTML page.
- Used headings and paragraphs.
- Added links and images.
- Created ordered and unordered lists.

---

# 📅 Day 2 - More HTML Elements

## What I Learned

On the second day, I explored more HTML elements that help organize information on a webpage. I learned how to display data using tables and collect user input using forms.

I also understood the importance of semantic HTML because it makes webpages easier to read and improves accessibility.

### Topics Covered

- Tables
- Forms
- Input Types
- Labels
- Buttons
- Textarea
- Select Dropdown
- Semantic HTML
- Header
- Main
- Section
- Footer

### What I Practiced

- Created tables with rows and columns.
- Designed a student registration form.
- Used different input fields.
- Organized content using semantic tags.

---

# 📅 Day 3 - Git & GitHub Basics

## What I Learned

On the third day, I learned version control using Git and how GitHub helps store projects online.

I understood that Git keeps track of every change made in a project, making collaboration and project management much easier.

### Topics Covered

- **Introduction to Git**  

  Git is a distributed version control system that helps developers track changes in their code, manage different versions of a project, and collaborate with others efficiently.
  
- **Introduction to GitHub**  

  GitHub is a cloud-based platform that hosts Git repositories, allowing developers to store, manage, collaborate on, and share their projects online.
  
- **Repository**  

  A repository (repo) is a storage location where a project's files, folders, and complete version history are kept using Git.
  
- **Branches** (Introduction)  
  Branches are separate versions of a project that allow developers to work on new features, bug fixes, or experiments without affecting the main code until the changes are ready to be merged.

### Git Commands Practiced

- **Clone**  
  `git clone` is a Git command used to create a copy of a remote repository on your local computer so you can work on the project.  
  ```
  git clone repo-url
  ```
  
- **Initialize Git**  
  `git init` creates a new Git repository in your project folder, allowing Git to start tracking changes.
  ```
  git init
  ```
  
- **Git Status**  
  `git status` shows the current state of your repository, including modified, staged, and untracked files.
  ```
  git status
  ```
  
- **Git Add**  
  `git add` stages selected files so they are ready to be included in the next commit.
  ```
  git add
  ```
  
- **Git Commit**  
  `git commit` saves the staged changes to the repository with a descriptive message, creating a new version of the project.
  ```
  git commit -m "Your message"
  ```
  
- **Git Push**  
  `git push` uploads your local commits to a remote repository, such as GitHub.
  ```
  git push origin main
  ```
  
- **Git Pull**
  `git pull` downloads the latest changes from the remote repository and merges them into your local repository.
  ```
  git pull origin main
  ```
### What I Practiced

- Created a Git repository.
- Connected it to GitHub.
- Uploaded my first project.
- Learned how commits save project history.

---

# 📅 Day 4 - Introduction to CSS

## What I Learned

On the fourth day, I started learning CSS, which is used to style webpages.

I learned different ways to apply CSS and how selectors help target HTML elements.

### Topics Covered

- **Inline CSS**  
  Inline CSS is written directly inside an HTML element using the style attribute and affects only that specific element.
  ```
  <p style="color:red">
  ```
  
- **Internal CSS**  
  Internal CSS is written inside the `<style>` tag within the `<head>` section of an HTML document and applies styles only to that page.
  ```
  <head>
    <style>
      p {
        color: red;
      }
    </style>
  </head>
  ```
  
- **External CSS**    
  External CSS is written in a separate .css file and linked to HTML using the `<link>` tag, allowing the same stylesheet to be used across multiple pages.
  ```
  <link rel="stylesheet" href="style.css">
  ```
  
- **Selectors**  
  CSS selectors are used to target HTML elements so that styles can be applied to them (e.g., element, class, and ID selectors).
  ```
  * {  
    padding: 0;
    margin: 0;
  }
  
  #p {  
    color: red;
  }

  .container {
    text-transform: uppercase;
  }
  ```
  
### What I Practiced

- Applied CSS using all three methods.
- Changed colors and fonts.
- Styled headings and paragraphs.
- Linked an external stylesheet.

---

# 📅 Day 5 - CSS Styling & Layout

## What I Learned

On the fifth day, I learned how CSS controls spacing, borders, and the layout of a webpage.

I also explored Flexbox and Grid, which make it easier to build responsive and organized layouts.

### Topics Covered

- **Naming Conventions**  
  Naming conventions are consistent and meaningful ways of naming classes and IDs to make CSS easier to read, maintain, and understand.

- **Embed Code**  
  Embedded CSS is written inside the <style> tag in the <head> section of an HTML document and applies styles only to that page.
  
- **Padding**  
  Padding is the space between an element's content and its border.
  ```
  p {
    padding: 10px;
  }
  ```
  
- **Margin**  
  Margin is the space outside an element's border that creates distance between it and other elements.
  ```
  p {
    margin: 10px auto;
  }
  ```
  
- **Box Model**  
  The CSS Box Model describes how every element is made up of content, padding, border, and margin, which together determine its total size and spacing.

- **Flexbox**  
  Flexbox is a one-dimensional CSS layout system used to align and distribute items efficiently in a row or column.
  ```
  div {
    display: flex;
  }
  ```
  
- **CSS Grid**  
  CSS Grid is a two-dimensional layout system used to create complex layouts with rows and columns.
  ```
  div {
    display: grid;
  }
  ```
  
- **Grid Template**  
  The grid-template properties (grid-template-columns and grid-template-rows) define the number and size of rows and columns in a CSS Grid layout.
  ```
  div {
    display: grid;
    grid-template-columns: 1fr 2fr;
  }
  ```

### What I Practiced

- Styled a complete webpage.
- Used padding and margin for spacing.
- Added borders and rounded corners.
- Worked with Flexbox for alignment.
- Created layouts using CSS Grid.

---

# 🛠 Projects Completed

- Basic HTML Webpage
- Student Registration Form
- HTML Practice Programs
- CSS Styling Practice
- Mini Layout Designs

---

# 💡 Skills Gained

- HTML Fundamentals
- Semantic HTML
- Forms and Tables
- CSS Basics
- Flexbox
- CSS Grid
- Git
- GitHub
- Version Control
- Basic Web Development Concepts

---

# 🎯 Conclusion

The first five days of my internship gave me a strong foundation in web development. I learned how websites are structured using HTML, how they are styled using CSS, and how Git and GitHub help manage projects efficiently. Along with learning theory, I practiced by creating webpages, forms, and layouts, which improved my confidence in building websites.
