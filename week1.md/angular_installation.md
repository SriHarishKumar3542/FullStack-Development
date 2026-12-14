
# Angular Installation

I started setting up Angular as part of my full stack development learning.

I visited the official Angular website and followed the installation instructions. Instead of downloading a separate installer, Angular CLI can be installed using npm commands.

## Steps I followed

### 1. Opened the Angular website

Visited the official Angular website:

https://angular.dev/

I went to the installation section:

https://angular.dev/installation

### 2. Checked Node.js and npm

Before installing Angular, I checked whether Node.js and npm were already installed on my system.

Opened CMD and executed:

```bash
node -v
```

```bash
npm -v
```

Both commands displayed their version numbers.

### 3. Installed Angular CLI

Angular CLI (Command Line Interface) is a tool that helps us create, develop, and manage Angular applications.

I opened CMD and executed the following command:

```bash
npm install -g @angular/cli
```

This command installed Angular CLI globally on my system.

### 4. Checked Angular CLI installation

After the installation was completed, I executed:

```bash
ng version
```

This displayed the installed Angular CLI version along with other Angular-related package information.

### 5. Created my first Angular project

To create a new Angular application, I executed:

```bash
ng new my-first-angular-app
```

Here, `my-first-angular-app` is the name of my project.

During project creation, Angular CLI asked a few configuration questions. I selected the options and allowed the installation process to complete.

Angular CLI automatically created the project folder and installed the required dependencies.

### 6. Opened the project folder

After the project was created, I moved into the project directory using:

```bash
cd my-first-angular-app
```

### 7. Ran the Angular application

To start the application, I executed:

```bash
ng serve --open
```

This command compiled the Angular application and started the development server.

The `--open` option automatically opened the application in my default browser.

The application was available at:

```text
http://localhost:4200/
```

I could see the default Angular application running successfully in my browser.

## Commands I used

| Command | Purpose |
|---|---|
| `node -v` | Check Node.js version |
| `npm -v` | Check npm version |
| `npm install -g @angular/cli` | Install Angular CLI |
| `ng version` | Check Angular CLI version |
| `ng new project-name` | Create a new Angular project |
| `cd project-name` | Move into the project folder |
| `ng serve --open` | Run the Angular application |

## What I learned

- Angular is a frontend framework used to build web applications.
- Angular CLI helps us create and manage Angular projects.
- npm is used to install Angular CLI and its dependencies.
- `ng new` creates a new Angular project.
- `ng serve` runs the application locally.
- Angular applications can be accessed through the browser using localhost.

## Next Step

Now that Angular is installed and my first application is running, I'll start exploring Angular fundamentals, including components, templates, data binding and TypeScript.

**One more step forward in my full stack development journey!**
