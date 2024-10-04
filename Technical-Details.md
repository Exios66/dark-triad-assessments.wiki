# Technical Details

This section provides information for developers and technical users about the architecture, technologies, and implementation details of the Dark Triad Assessments Web Application.

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with CSS Variables for theming
- **Charts and Visualizations**: Chart.js library
- **Mathematical Computations**: Math.js library
- **LaTeX Rendering**: MathJax library
- **Version Control**: Git (hosted on GitHub)

## Application Structure

The application is primarily contained within a single `index.html` file, which includes embedded CSS and JavaScript. This structure was chosen for simplicity and ease of deployment as a static site.

### Key Components

1. **HTML Structure**
   - Semantic HTML5 elements for improved accessibility and SEO
   - Modular sections for different assessments and features

2. **CSS Styling**
   - Use of CSS variables for easy theming and dark mode implementation
   - Responsive design using flexbox and media queries
   - Animations for smooth transitions and improved user experience

3. **JavaScript Functionality**
   - Object-oriented approach for organizing assessment questions and logic
   - Event-driven programming for user interactions
   - Modular functions for different statistical analyses and visualizations

## Key Features Implementation

### Dark Mode
- Implemented using CSS variables and a JavaScript toggle function
- Dynamically updates chart colors for consistency

### Assessment Engine
- Uses a question bank stored in a JavaScript object
- Implements auto-advance functionality using `setInterval`
- Calculates scores based on user responses, accounting for reversed items

### Data Export/Import
- Utilizes the `Blob` API an