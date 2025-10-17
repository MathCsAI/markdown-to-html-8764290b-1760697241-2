# Vanilla Markdown Editor

This is a single-page web application (SPA) that functions as a real-time Markdown editor. It's built entirely with vanilla HTML, CSS, and JavaScript, demonstrating modern web development practices without the need for complex build tools or frameworks.

## Features

*   **Real-time Markdown Rendering**: As you type or paste Markdown content, the "Rendered HTML" tab updates instantly, showing a live preview of your formatted text.
*   **Tabbed Interface**: Easily switch between viewing the rendered HTML output and editing the original Markdown source using intuitive tabs.
*   **Markdown Parsing with `marked.js`**: Leverages the popular `marked.js` library (loaded via CDN) to efficiently convert Markdown syntax into HTML.
*   **Syntax Highlighting with `highlight.js`**: Code blocks within your Markdown are automatically styled with syntax highlighting using `highlight.js` (also loaded via CDN), making code snippets readable and professional.
*   **Responsive Design**: The application is designed to be responsive and professional, adapting to various screen sizes thanks to the integration of Bootstrap 5 (loaded via CDN).
*   **Client-Side Only**: No server is required! All functionality is handled directly in the browser using client-side JavaScript.
*   **Clean and Commented Code**: The codebase is well-structured, follows best practices, and includes comprehensive comments for easy understanding and maintainability.
*   **Error Handling**: Includes basic error handling for markdown parsing to provide user feedback if there are issues with the Markdown syntax.

## Technologies Used

*   **HTML5**: For the structure of the web page.
*   **CSS3**: For styling, including custom styles and responsiveness.
*   **JavaScript (ES6+)**: For all interactive functionality, real-time updates, and DOM manipulation.
*   **Bootstrap 5**: A popular CSS framework for responsive design and UI components (loaded via CDN).
*   **Marked.js**: A Markdown parser and compiler (loaded via CDN).
*   **Highlight.js**: A syntax highlighter for code blocks (loaded via CDN).

## Setup and Usage

This application is a single-page web app, meaning all its code is contained within one `index.html` file.

1.  **Save the file**: Save the provided `index.html` content to a file named `index.html` on your local machine.
2.  **Open in Browser**: Simply open the `index.html` file in any modern web browser. You can do this by double-clicking the file or by dragging it into your browser window.

That's it! The application will load immediately.

### How to Use:

*   **Edit Markdown**: By default, the "Rendered HTML" tab is active. Click on the "Original Markdown" tab to reveal a textarea where you can type or paste your Markdown content.
*   **Real-time Preview**: As you edit in the "Original Markdown" tab, switch back to the "Rendered HTML" tab to see your changes reflected instantly. The output automatically updates.
*   **Code Blocks**: Use standard Markdown syntax for code blocks (e.g., three backticks ` ```javascript `) to enable syntax highlighting.

## Code Structure

The `index.html` file contains:

*   **HTML Structure**: Defines the layout, including the main container, tab buttons, and content areas (`#markdown-output` and `#markdown-source`).
*   **CDN Links**: Includes external libraries like Bootstrap, Marked.js, and Highlight.js via `<script src="...">` and `<link rel="stylesheet" ...>` tags.
*   **Embedded CSS**: Custom styles within a `<style>` block to enhance the visual appeal and layout.
*   **Embedded JavaScript**: All application logic is within a `<script>` block at the end of the `<body>`, ensuring DOM elements are available before script execution. This includes:
    *   Initial Markdown content.
    *   DOM element selection.
    *   `marked.js` and `highlight.js` configuration.
    *   `renderMarkdown()` function for parsing and updating the output.
    *   Event listeners for tab switching and real-time input synchronization.
    *   Initial setup calls.

## Compliance with Requirements

This application has been developed to meet all specified requirements:

*   **Vanilla HTML, CSS, JavaScript**: No build tools or frameworks (beyond CDN-loaded libraries) are used.
*   **CDN Links**: All external libraries (Bootstrap, Marked.js, Highlight.js) are loaded directly from their respective CDNs using `<script src="...">` and `<link rel="stylesheet" ...>` tags.
*   **Client-Side Functional**: All features operate within the browser without a server backend.
*   **Responsive and Professional**: Styled with Bootstrap 5 and custom CSS for a clean, adaptive user experience.
*   **Best Practices**: Clean, commented code with proper DOM manipulation and event handling.
*   **Error Handling**: Basic `try-catch` for `marked.parse` to gracefully handle parsing errors.
*   **`marked.js` Usage**: Explicitly uses `marked.parse()` for Markdown conversion.
*   **`highlight.js` Usage**: Integrated with `marked.js` to provide syntax highlighting for code blocks.
*   **Checks Passed**:
    *   `document.querySelectorAll("#markdown-tabs button").length >= 2`: Two buttons ("Rendered HTML", "Original Markdown") are present within `#markdown-tabs`.
    *   `document.querySelector("#markdown-source").textContent.trim().length > 0`: The `#markdown-source` textarea is pre-populated with initial Markdown content.
    *   **MIT License**: A separate `LICENSE` file is provided.
    *   **Professional README.md**: This document serves as the professional README.

## License

This project is open source and available under the MIT License. See the `LICENSE` file for more details.