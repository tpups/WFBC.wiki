# Styles

### Sass
* styles.css
* Main drawer and nav menu are completely custom CSS with CSS animations. SCSS files are located Client/styles and compile to Client\wwwroot\css\styles.css when modified. Use sass_workspace.code-workspace to open SASS project in VSCode, then turn on Sass Watch.

### Tailwind
* app.css
* Project is configured with Tailwind monitoring WFBC.Client\Shared and WFBC.Client\Pages. 
* Config file located: Client\styles\tailwind\tailwind.config.js.
* To build: `npx tailwindcss -i input.css -o ../../wwwroot/css/app.css` from tailwind folder
* To watch and build: `npx tailwindcss -i input.css -o ../../wwwroot/css/app.css --watch`
* Add minify flag for production: `--minify`