Welcome to the Hubble project! Follow this guide to set up the development environment and start working on the project.

## Prerequisites
Before setting up the project, ensure you have the following tools installed:

Node.js: Version 16 or later ([Download here](https://nodejs.org/))
npm: Comes with Node.js (Check version: `npm -v`)
Git: Version control system ([Download here](https://git-scm.com/))

## Step 1: Clone the Repository
Clone the Hubble repository to your local machine:

```bash
git clone https://github.com/OmgRod/hubble.git
```
Navigate to the project directory:

```bash
cd hubble
```

## Step 2: Install Dependencies
Install all the necessary Node.js packages using npm:

```bash
npm install
```
This will read the `package.json` file and install all required dependencies for the project.

## Step 3: Set Up Environment Variables
Create a `.env` file in the root of the project directory. Use the `.env.example` file (if available) as a template:

```bash
cp .env.example .env
```
Open the `.env` file and update the values according to your setup.

## Step 4: Run the Application
Start the development server using the following command:

```bash
npm start
```
If you're using `nodemon` for automatic restarts during development, you can run:

```bash
npm run dev
```
Once the server is running, open your browser and navigate to:

```bash
http://localhost:3000
```
You should see the Hubble application running locally.

## Step 5: Running Tests (coming soon)
To ensure everything is set up correctly, run the test suite:

```bash
npm test
```
This will execute all the tests in the project. If the tests pass, you're ready to start contributing!

## Step 6: Coding Standards
Make sure your code follows the project standards. Check for linting errors before committing your changes:

```bash
npm run lint
```
Fix any linting issues using:

```bash
npm run lint:fix
```

## Step 7: Contribute
1. Create a new branch for your feature or bug fix:

```bash
git checkout -b feature-name
```
2. Make your changes and test them thoroughly.
3. Commit your changes with a descriptive message:

```bash
git commit -m "Add feature-name to improve user experience"
```
4. Push your changes to your forked repository:

```bash
git push origin feature-name
```
5. Submit a pull request to the `main` branch of the original repository.

## Troubleshooting
### Common Issues
- **Port Already in Use**:
   If the server fails to start because the port is in use, change the `PORT` value in your `.env` file or stop the process using the port:

```bash
kill -9 $(lsof -t -i:3000)
```
- Dependency Issues:
   If you encounter dependency errors, try deleting `node_modules` and reinstalling:

```bash
rm -rf node_modules
npm install
```

You're all set! If you encounter any issues or have questions, refer to the wiki or open an issue on GitHub.

Happy coding! 🚀