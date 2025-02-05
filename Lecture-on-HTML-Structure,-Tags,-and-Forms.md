### **Lecture on HTML Structure, Tags, and Forms**

### **1. Structure of an HTML Document**
An HTML document follows a standard structure that helps web browsers understand and render content properly.

#### **Basic Anatomy**
- `<!DOCTYPE html>`: Declares the document type and version of HTML (HTML5).
- `<html>`: The root element that wraps all HTML content.
- `<head>`: Contains meta-information, links to stylesheets, scripts, and the title of the page.
  - `<meta charset="UTF-8">`: Defines the character encoding.
  - `<title>`: Sets the page title shown in the browser tab.
  - `<link>`: Links external stylesheets.
  - `<script>`: Includes JavaScript files.
- `<body>`: Contains the visible content of the webpage, such as text, images, and interactive elements.

### **2. Non-Semantic HTML Tags**
Non-semantic tags do not provide meaningful information about their content.

- `<div>`: A block-level container used for grouping elements, often styled using CSS.
- `<span>`: An inline container used to style or manipulate small parts of text within a larger block.

#### **Example**
```html
<div class="container">
  <p>This is a <span style="color: red;">highlighted</span> text.</p>
</div>
```

### **3. Semantic HTML Tags**
Semantic tags describe the meaning of their content, improving readability and accessibility.

- `<header>`: Represents introductory content, such as a logo or navigation links.
- `<footer>`: Represents the bottom section, usually containing contact details or copyright information.
- `<article>`: Defines a self-contained piece of content (e.g., blog posts).
- `<section>`: Groups related content within a webpage.

#### **Example**
```html
<header>
  <h1>Website Title</h1>
</header>
<section>
  <article>
    <h2>Article Title</h2>
    <p>Article content goes here.</p>
  </article>
</section>
<footer>
  <p>© 2025 My Website</p>
</footer>
```

### **4. Forms and Inputs**
Forms allow users to submit data to a web server.

#### **Form Elements**
- `<form>`: Wraps input fields and sends data using the `action` (URL) and `method` (GET/POST) attributes.
- `<input>`: A versatile tag for text fields, checkboxes, radio buttons, and more.
  - `type="text"`: Single-line text input.
  - `type="email"`: Email validation.
  - `type="password"`: Password field.
- `<textarea>`: A multi-line text input.
- `<button>`: A clickable button to submit the form.

#### **Example**
```html
<form action="/submit" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required>
  
  <label for="message">Message:</label>
  <textarea id="message" name="message"></textarea>
  
  <button type="submit">Submit</button>
</form>
```

Would you like me to include exercises or a quiz for students?
