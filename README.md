# codeyourfuture-intro-to-programming
My learning journey, programming fundamentals, practical exercises, projects and achievements from CodeYourFuture's Intro to Programming programme.


# CodeYourFuture – Intro to Programming (ITP)

![Programming](https://img.shields.io/badge/Focus-Programming-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Learning-yellow)
![HTML](https://img.shields.io/badge/HTML5-Frontend-orange)
![CSS](https://img.shields.io/badge/CSS3-Styling-blue)
![Git](https://img.shields.io/badge/Git-Version_Control-red)
![GitHub](https://img.shields.io/badge/GitHub-Projects-black)

## About This Repository

Welcome to my CodeYourFuture Intro to Programming (ITP) learning
repository.

This repository documents my learning journey, technical development,
practical exercises, programming concepts, and achievements throughout
my studies with CodeYourFuture.

My objective is not simply to learn how to write code, but to understand
how programming works, develop logical thinking, solve problems, and
build practical applications.

This repository serves as a record of my progress and a reference
for the concepts and techniques I have learned.

---

## About CodeYourFuture

[CodeYourFuture](https://codeyourfuture.io/) is a non-profit
organisation that helps people from disadvantaged backgrounds
access careers in the technology industry.

Through its training programmes, learners develop technical
knowledge, practical experience, collaboration skills, and
professional development capabilities.

I am grateful for the opportunity to learn through this programme
and to develop my skills as an aspiring software developer.

---

## Learning Objectives

During my programming studies, I focused on developing the following
foundational skills:

- Understanding programming fundamentals.
- Learning how HTML structures web pages.
- Using CSS to style web content.
- Understanding JavaScript syntax and logic.
- Working with variables, functions, objects, and arrays.
- Understanding the Document Object Model (DOM).
- Responding to user interactions and browser events.
- Working with APIs and external data.
- Understanding asynchronous JavaScript.
- Using Git and GitHub for version control.
- Debugging code and investigating problems.
- Writing readable, maintainable code.
- Developing independent problem-solving skills.

---

## Technical Skills and Concepts

### 1. HTML – Structure of Web Pages

HTML (HyperText Markup Language) provides the structure
and content of web pages.

Concepts explored:

- HTML document structure.
- Semantic HTML elements.
- Headings and paragraphs.
- Links and images.
- Forms and form controls.
- Labels and inputs.
- Buttons.
- Containers and the `<div>` element.
- Accessibility fundamentals.

Example:

```html
<form action="result.html" method="GET">
  <div>
    <label for="username">Your name:</label>
    <input
      type="text"
      id="username"
      name="username"
    >
  </div>

  <button type="submit">Submit</button>
</form>

```

## 2. CSS – Styling Web Pages

CSS (Cascading Style Sheets) controls the presentation
and visual appearance of web pages.

Concepts explored:
```
- CSS selectors.
- Classes and IDs.
- Colours and typography.
- Margins and padding.
- Borders and backgrounds.
- Layout and positioning.
- Responsive design fundamentals.
```

## 3. JavaScript – Programming Fundamentals

JavaScript makes web pages interactive and allows developers
to implement application logic.

Concepts explored:
```
- Variables (let and const).
- Data types.
- Strings and numbers.
- Boolean values.
- Operators and expressions.
- Conditional statements.
- Loops.
- Functions.
- Parameters and return values.
- Arrays and objects.
- Array methods.
- Scope and closures.
- Error handling.
- Problem-solving and logical thinking.
```

Example:
```javascript
function calculateTotal(price, quantity) {
  const total = price * quantity;
  return total;
}

const result = calculateTotal(10, 3);

console.log(result);
```

## 4. The Document Object Model (DOM)

The DOM represents an HTML document as a structure
that JavaScript can access and manipulate.

Concepts explored:
```
- Understanding DOM elements.
- Selecting HTML elements.
- document.querySelector().
- document.getElementById().
- Updating text and HTML content.
- Changing element attributes.
- Creating and removing elements.
- Adding event listeners.
- Responding to user interactions.
```

## 5. Events and User Interaction

Events allow web applications to respond to actions
performed by users or the browser.

Examples include:
```
- Clicking buttons.
- Typing into input fields.
- Submitting forms.
- Changing form values.
- Listening for keyboard events.
```
Example:
```javascript
const button = document.querySelector("button");

button.addEventListener("click", function () {
  console.log("The button was clicked!");
});
```

## 6. APIs and Asynchronous JavaScript

Modern applications frequently communicate with external
services to retrieve and process information.

Concepts explored:
```
- Understanding APIs.
- HTTP requests.
- JSON data.
- The Fetch API.
- Promises.
- .then() and .catch().
- async and await.
- Handling asynchronous operations.
- Understanding latency.
- Error handling.
- Working with API responses.
```
Example:
```javascript
async function getData() {
  try {
    const response = await fetch(
      "https://api.github.com/users/salahalsabhi"
    );

    if (!response.ok) {
      throw new Error("Failed to retrieve data");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

getData();
```

## 7. Git and GitHub – Version Control

Version control is an essential part of software development.

I developed practical experience with Git and GitHub,
including:
```
- Creating and cloning repositories.
- Forking repositories.
- Understanding local and remote repositories.
- Creating and switching branches.
- Understanding the main branch.
- Staging changes.
- Creating commits.
- Pushing changes to GitHub.
- Pulling and fetching updates.
- Understanding merge conflicts.
- Creating Pull Requests.
- Reviewing code and responding to feedback.
- Collaborating through GitHub.
```
Commands frequently used:
```
git clone <repository-url>
```
```
git status
```
```
git branch
```
```
git switch -c feature/my-feature
```
```
git add .
```
```
git commit -m "Describe my changes"
```
```
git push origin feature/my-feature
```

## 8. Debugging and Problem-Solving

Debugging is an important part of programming.

I developed an understanding of how to investigate
problems rather than simply trying random changes.

Topics explored:
```
- Using console.log().
- Inspecting variable values.
- Understanding error messages.
- Using browser developer tools.
- Identifying incorrect assumptions.
- Testing functions.
- Breaking problems into smaller steps.
- Reading and understanding existing code.
```
Practical Projects and Experience
The following projects and exercises demonstrate how
I applied programming concepts in practice.
Project TV Show
A web application developed as part of my CodeYourFuture
coursework.

Repository:
```
Project TV Show
```
Live application:
View the deployed application

Key features developed:
```
- Retrieving television show information from an API.
- Displaying TV show information dynamically.
- Creating show cards using JavaScript.
- Displaying episodes for selected shows.
- Searching for shows and episodes.
- Filtering and selecting episodes.
- Navigating between different views.
- Managing application state.
- Implementing request caching.
- Preventing outdated asynchronous responses
  from updating the interface.
- Refactoring code into reusable functions.
```
# Important lessons:

- Separating responsibilities between functions.
- Writing reusable code.
- Working with asynchronous data.
- Managing application state.
- Improving code readability.
- Responding to code review feedback.
- Understanding the importance of maintainability.

# Book Library
A JavaScript exercise focused on managing a collection
of books.

Concepts practised:
```
- Working with arrays and objects.
- Collecting information from form inputs.
- Adding and deleting books.
- Validating user input.
- Updating the DOM.
- Managing application data.
```
# Programmer Humour
A practical exercise involving dynamic content and
working with images.

Concepts practised:
```
- Working with external content.
- Displaying information dynamically.
- Understanding image accessibility.
- Using meaningful alternative text.
```
# CodeWars API
An optional exercise involving reusable custom elements
and external API data.

Concepts practised:
```
- Working with API responses.
- Creating reusable JavaScript components.
- Displaying programming statistics.
- Improving component organisation.
```
# Development Tools
The tools and technologies used during my learning journey
include:
Tool	Purpose
HTML5	Web page structure
CSS3	Styling and layout
JavaScript	Programming and interactivity
Git	Version control
GitHub	Repository hosting and collaboration
Linux / AnduinOS	Development environment
Terminal	Running commands and Git operations
Browser Developer Tools	Debugging and inspection
VS Code	Code editing
Netlify	Application deployment
What I Learned
One of the most important lessons from this journey is that
programming is not only about memorising syntax.

It is about understanding how different parts of an application
work together.

I learned the importance of:
```
- Breaking complex problems into smaller tasks.
- Understanding the logic before writing code.
- Reading documentation.
- Testing assumptions.
- Learning from errors.
- Asking questions and researching solutions.
- Writing code that other developers can understand.
- Receiving and applying constructive feedback.
- Working collaboratively.
- Continuously improving existing solutions.
```
I also learned that understanding why a solution works
is just as important as knowing how to implement it.

# Digital Achievement
Intro to Programming – CodeYourFuture
I am proud to have received the CodeYourFuture
Intro to Programming digital badge.

This badge represents an important milestone in my
programming learning journey.

Credential provider: Accredible

View my digital badge

Note: Replace the placeholder above with the public credential
URL after confirming that the badge can be viewed publicly.
Do not publish the private invitation URL from the email.
Continuing My Learning Journey
Completing coursework is not the end of learning.

I intend to continue strengthening my programming foundations
and developing practical experience through independent projects.

My areas of continued development include:
- JavaScript and advanced programming concepts.
- Data structures and algorithms.
- Web development.
- API integration.
- Software design and code quality.
- Testing and debugging.
- Computer science fundamentals.
- Git and collaborative development.
- Cybersecurity and cloud technologies.


My long-term objective is to build a strong technical foundation
and progress towards a career in the technology industry.

Connect With Me
GitHub:
github.com/salahalsabhi

LinkedIn:
[Add your LinkedIn profile URL]

I welcome opportunities to learn, collaborate, contribute
to projects, and connect with people in the technology community.
Acknowledgements
A special thank you to CodeYourFuture, its volunteers,
mentors, instructors, reviewers, and fellow learners.

Your support, feedback, and guidance have contributed
to my development and confidence as a programmer.

Keep learning. Keep building. Keep improving.

## Hashtags

#CodeYourFuture #IntroToProgramming #Programming
#JavaScript #HTML #CSS #WebDevelopment
#SoftwareDevelopment #Git #GitHub
#ComputerScience #ContinuousLearning
#TechJourney #FutureDeveloper

