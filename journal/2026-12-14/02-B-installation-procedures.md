# Study Experiment: Installation Procedure of Full Stack Development Tools

**Date:** 14 December 2026

## 1. Aim

To install, configure and verify the essential tools and technologies required for Full Stack Web Development.

## 2. Software and Tools Required

1. Node.js and npm
2. Express.js
3. Angular
4. React with Vite
5. MongoDB Community Server and MongoDB Compass

## 3. Installation Procedure

### 3.1 Node.js and npm

1. Installed Node.js (v24.24.0) along with npm (v11.21.3).
2. Verified the installation and confirmed that both tools were accessible through the terminal.

```powershell
node -v
npm.cmd -v
```

### 3.2 Express.js

1. Created a Node.js project and initialized it using npm.
2. Installed Express.js as a project dependency.
3. Created a basic Express server using JavaScript.
4. Started the server and verified it at `http://localhost:3000`.

```powershell
npm.cmd init -y
npm.cmd install express
node server.js
```

### 3.3 Angular

1. Installed Angular CLI globally using npm.
2. Created a new Angular application.
3. Installed the required dependencies.
4. Started the development server and accessed the application at `http://localhost:4200`.

```powershell
npm.cmd install -g @angular/cli
ng.cmd new angular-practice
cd angular-practice
ng.cmd serve
```

### 3.4 React with Vite

1. Created a React application using Vite.
2. Selected React with JavaScript and ESLint.
3. Installed the required dependencies.
4. Started the development server and accessed the application at `http://localhost:5173`.

```powershell
npm.cmd create vite@latest react-practice
cd react-practice
npm.cmd install
npm.cmd run dev
```

### 3.5 MongoDB

1. Installed MongoDB Community Server and MongoDB Compass.
2. Connected to the local MongoDB server using `mongodb://localhost:27017`.
3. Created a database named `fullstack_practice`.
4. Created a collection named `users`.

## 4. Verification

| Tool | Verification |
|---|---|
| Node.js and npm | Version checks successful |
| Express.js | Server running on port 3000 |
| Angular | Application running on port 4200 |
| React with Vite | Application running on port 5173 |
| MongoDB | Local connection established; database and collection created |

## 5. Troubleshooting

| Tool | Issue Encountered | Cause | Solution |
|---|---|---|---|
| Node.js / npm | PowerShell blocked the execution of `npm.ps1`. | PowerShell execution policy restricted script execution. | Used `npm.cmd` instead of `npm`. |
| Angular | PowerShell blocked the execution of `ng.ps1`. | PowerShell execution policy restricted script execution. | Used `ng.cmd` instead of `ng`. |
| React with Vite | `spawnSync cmd.exe ENOENT` error during automatic dependency installation. | The installer process was unable to launch `cmd.exe`. | Navigated into the project directory and manually executed `npm.cmd install`, followed by `npm.cmd run dev`. |
| MongoDB | Installer could not automatically close applications that were using certain files. | Running applications were holding files required by the installer. | Closed the applications using those files and proceeded with the installation. |

No significant installation issues were encountered with Express.js.

## 6. Result

The essential tools required for Full Stack Web Development were successfully installed and configured. Basic applications were executed using Express.js, Angular and React, and MongoDB was connected locally. The encountered installation issues were resolved, and the development environment was successfully established.