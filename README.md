# 🌐 Personal Developer Portfolio Website – CodeAlpha Internship

![HTML5](https://img.shields.io/badge/HTML5-Structure-orange?logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue?logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactivity-yellow?logo=javascript)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-Icons-528DD7?logo=fontawesome)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Key Skills:** HTML5 | CSS3 | JavaScript | Responsive Web Design | Flexbox | Media Queries | DOM Manipulation | Event Handling | Smooth Scrolling | Hamburger Navigation | UI/UX Design | Font Awesome

---

## 📌 Project Overview

The **Personal Developer Portfolio Website** is a responsive frontend web application developed as part of **Task 3 of the CodeAlpha Internship**.

The website serves as a personal digital portfolio to showcase professional skills, resume information, projects, and contact details in one place.

It provides visitors with an organized way to explore a developer's background, technical abilities, and project experience through an interactive and responsive user interface.

The project demonstrates practical frontend development skills using HTML5, CSS3, and JavaScript.

## 🎯 Project Objectives

- Build a personal portfolio website from scratch.
- Create a professional online presence.
- Organize personal information into meaningful sections.
- Showcase technical skills and completed projects.
- Implement responsive navigation for mobile devices.
- Apply CSS Flexbox and media queries.
- Add smooth scrolling between webpage sections.
- Use JavaScript to handle interactive UI components.
- Improve understanding of frontend design and user experience.

## ✨ Features

### 1. Responsive Design

The portfolio adapts its layout to different screen sizes, including desktop, tablet, and mobile devices.

CSS media queries and Flexbox help create a flexible layout.

### 2. Mobile Hamburger Navigation

A hamburger menu provides navigation on smaller screens.

JavaScript controls the mobile menu toggle, allowing users to open and close the navigation menu.

### 3. Smooth Scrolling

Navigation links support smooth transitions between different sections of the portfolio.

Sections include:
- Home
- About
- Skills
- Projects
- Contact

### 4. Project Showcase

The projects section displays selected projects with descriptions and relevant tags.

This allows visitors to understand the purpose and technologies associated with each project.

### 5. Interactive User Interface

The website includes hover effects on skill cards and buttons to improve the visual interaction and user experience.

### 6. Skills Section

The skills section highlights technical abilities in an organized visual format.

### 7. Resume and Contact Information

The portfolio acts as a central place for visitors to explore resume-related information and contact details.

---

## 🛠️ Technologies Used

### 1. HTML5 – Website Structure

HTML stands for HyperText Markup Language.

It is the standard markup language used to define the structure and content of webpages.

**Application in this project:**
- Creating webpage sections.
- Defining navigation links.
- Displaying project information.
- Organizing skills and personal details.
- Creating buttons and interactive elements.

Example:

```html
<header>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home">
    <h1>Welcome to My Portfolio</h1>
    <p>Developer Portfolio Website</p>
</section>
```

### 2. CSS3 – Styling and Layout

CSS stands for Cascading Style Sheets.

It controls the appearance, layout, colors, spacing, and responsiveness of webpages.

**Application in this project:**
- Styling navigation menus.
- Designing portfolio sections.
- Creating skill cards.
- Applying hover effects.
- Managing spacing and alignment.
- Building responsive layouts.

**CSS concepts used:**

**Flexbox**

Flexbox is a CSS layout model used to arrange elements in rows or columns.

Example:

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
}
```

**Media Queries**

Media queries apply different CSS styles depending on screen dimensions and device characteristics.

Example:

```css
@media (max-width: 768px) {
    .navigation {
        flex-direction: column;
    }
}
```

### 3. JavaScript – Interactivity

JavaScript is a programming language that adds dynamic behavior and interactivity to webpages.

**Application in this project:**
- Controlling the hamburger menu.
- Handling navigation interactions.
- Managing menu visibility.
- Supporting interactive webpage behavior.

Example:

```javascript
const menu = document.querySelector(".menu");
const menuToggle = document.querySelector(".menu-toggle");

menuToggle.addEventListener("click", () => {
    menu.classList.toggle("active");
});
```

*This is an illustrative example of a mobile menu toggle; refer to the actual `script.js` for the implementation used in the project.*

### 4. Font Awesome – Icons

Font Awesome is an icon library that provides scalable vector icons for websites.

**Application in this project:**
- Displaying visual icons.
- Improving navigation and section presentation.
- Making interface elements more recognizable.

---

## 🧠 Important Web Development Concepts

### 1. Responsive Web Design

Responsive Web Design is an approach to building websites that adapt to different screen sizes and devices.

A responsive website provides a consistent user experience across desktops, tablets, and mobile phones.

Common techniques:
- CSS media queries.
- Flexible layouts.
- Relative sizing.
- Flexbox.
- Responsive navigation.

### 2. DOM Manipulation

DOM stands for Document Object Model.

It represents an HTML document as a tree of objects that JavaScript can access and modify.

Example:

```javascript
document.querySelector(".menu");
```

This selects the first element matching the specified CSS selector.

**Application:** Selecting navigation elements and changing their classes to open or close the mobile menu.

### 3. Event Handling

Event handling allows JavaScript to respond to user interactions.

Examples include:
- Mouse clicks.
- Button clicks.
- Keyboard input.
- Form interactions.

Example:

```javascript
element.addEventListener("click", function () {
    console.log("Element clicked");
});
```

### 4. Smooth Scrolling

Smooth scrolling creates a gradual transition when navigating to different sections of a webpage.

Example:

```css
html {
    scroll-behavior: smooth;
}
```

### 5. CSS Hover Effects

Hover effects change the appearance of an element when the user moves the mouse pointer over it.

Example:

```css
.card {
    transition: transform 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
}
```

### 6. User Interface and User Experience

**User Interface (UI)** refers to the visual elements through which users interact with a website.

**User Experience (UX)** focuses on how easy, intuitive, and convenient the website is to use.

A good portfolio should provide:
- Clear navigation.
- Readable content.
- Consistent styling.
- Organized sections.
- Responsive layouts.
- Easy access to projects and contact information.

---

## 📁 Project Structure

```text
CodeAlpha_Build_Your_Own_Portfolio_Site/
│
├── index.html       # Portfolio webpage structure
├── style.css        # Styling and responsive layout
├── script.js        # JavaScript interactivity
│
└── README.md        # Project documentation
```

## ⚙️ How to Run the Project

### Prerequisites

- A modern web browser.
- Visual Studio Code or another code editor.
- Git (optional).

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/CodeAlpha_Build_Your_Own_Portfolio_Site.git
```

### Step 2: Navigate to the Project Folder

```bash
cd CodeAlpha_Build_Your_Own_Portfolio_Site
```

### Step 3: Open the Project

Open the folder in Visual Studio Code.

### Step 4: Run the Website

Open `index.html` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code for local development.

No backend server or database is required.

## 🧪 How to Explore the Website

1. Open the portfolio website.
2. Explore the Home section.
3. Navigate to the About section.
4. Review the Skills section.
5. Explore the project showcase.
6. Visit the Contact section.
7. Test the navigation menu on a smaller screen.
8. Check the smooth scrolling and hover interactions.

## 🌟 Key Learning Outcomes

Through this project, I gained practical experience in:

- Building a personal portfolio website.
- Structuring webpages using HTML5.
- Styling interfaces using CSS3.
- Creating flexible layouts using Flexbox.
- Implementing responsive design with media queries.
- Adding JavaScript-based interactions.
- Working with DOM elements and events.
- Creating mobile-friendly navigation.
- Implementing smooth scrolling.
- Using Font Awesome icons.
- Improving UI/UX design skills.

## 🚀 Future Enhancements

Potential improvements include:

- Adding a downloadable resume.
- Integrating a working contact form.
- Adding project filtering functionality.
- Including project demonstrations and GitHub links.
- Adding animations and scroll-based effects.
- Implementing a dark/light theme switcher.
- Improving accessibility.
- Integrating a backend contact form service.

## 🙏 Acknowledgement

I sincerely thank **CodeAlpha** for providing the opportunity to develop a personal portfolio website and gain practical experience in frontend development.

This project helped strengthen my understanding of HTML, CSS, JavaScript, responsive design, and interactive web interfaces.

---

**Author:** Bhuvaneshwari Rebba  
**Internship Organization:** CodeAlpha  
**Project:** Task 3 – Build Your Own Portfolio Site  
**Domain:** Frontend Development

**GitHub Repository:** [CodeAlpha_Build_Your_Own_Portfolio_Site](https://github.com/Bhuvaneshwari244/CodeAlpha_Build_Your_Own_Portfolio_Site)

**LinkedIn:** [View Project Post](https://www.linkedin.com/posts/bhuvaneshwari-rebba-650800280_codealpha-internship-frontenddevelopment-activity-7410583072649314304-wUDM)

⭐ If you find this project useful, feel free to explore the repository!
