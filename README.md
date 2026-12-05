# Test Website

This project is a basic web application with minimal features.

## Setup and Installation

1. Copy the repository link from GitHub.
2. Run this command in Visual Studio Code with Git installed:

   ```bash
   git clone https://github.com/adnageeTT/docs-as-code-starter.git
   ```

3. Open the `index.html` file in your browser to access the website.

## Usage

The site has one button. Open `index.html` in your browser and click the button to see it work.

To serve the site locally instead, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Contributing

1. Open a GitHub **Issue** describing the bug, feature or documentation gap.
2. Create a new branch from `main` (for example `docs/short-description`).
3. Commit your changes with clear messages.
4. Open a **Pull Request** targeting `main` and reference the issue in the description (for example `Closes #1`).
5. Wait for the CI checks to pass, then merge.

## Automation (CI/CD)

Every push and pull request to `main` runs a GitHub Actions workflow that checks that `index.html` and `README.md` exist, and that the README contains a heading and a code block.