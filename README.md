# Market Project

A clean and minimal React starter template bootstrapped with [Create React App](https://github.com/facebook/create-react-app). All unnecessary default boilerplate files, assets, and code lines have been removed to provide a clean slate for development.

## Project Structure

The project has been cleaned up to contain only the essential files:

```text
market/
├── public/
│   └── index.html      # Main HTML template containing the root div
├── src/
│   ├── App.css         # Component-specific styles for App
│   ├── App.js          # Root React component (currently empty/clean)
│   ├── index.css       # Global stylesheet
│   └── index.js        # Entry point of the React application
├── package.json        # Project manifest, dependencies, and scripts
└── README.md           # Project documentation
```

### File Details

- **`src/index.js`**: Mounts the main `App` component to the DOM root element (`#root`) within React's StrictMode.
- **`src/App.js`**: The root component of the React application, cleaned of the default Create React App content.
- **`public/index.html`**: The HTML page template that loads the React app.

---

## Available Scripts

In the project directory, you can run the following scripts:

### `npm start`

Runs the app in development mode.  
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload if you make edits. You will also see any lint errors in the console.

### `npm run build`

Builds the app for production to the `build` folder.  
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes. Your app is ready to be deployed!

### `npm test`

Launches the test runner in the interactive watch mode.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc.) right into your project so you have full control over them.
