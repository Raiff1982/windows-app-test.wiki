Welcome to the Windows App Test Wiki!

This Wiki provides comprehensive documentation for the Windows App Test project, including setup instructions, usage guidelines, and developer notes. Navigate through the sections to learn more about the project.

Setup Instructions
Prerequisites
Windows 10 or later.

Winget installed and configured on your system.

Visual Studio 2019 or later.

Building the Project
Clone the repository:

Sh

Copy
git clone <repository-url>
Open the solution in Visual Studio:

Locate and open the windows app test.sln file.

Build the solution:

Right-click on the solution in Solution Explorer and select Build.

Run the application:

Locate the executable in the x64\Release or x64\Debug folder and run it.

Usage
Launching the Application
Run the Executable:

Locate the windows app test.exe file in the Release or Debug folder.

Double-click to launch the application.

Navigating the Menu
File: Exit the application.

Help: View the About dialog.

Install: Select and install software.

Installing Software
Select Software:

Use the Install menu to choose the software you want to install.

Follow Prompts:

Follow the on-screen prompts to complete the installation process.

Software Options
Python: winget install Python.Python.3

Visual Studio Code: winget install Microsoft.VisualStudioCode

Git: winget install Git.Git

Node.js: winget install OpenJS.NodeJS

Docker: winget install Docker.DockerDesktop

Java: winget install Oracle.JavaRuntimeEnvironment

Notepad++: winget install Notepad++.Notepad++

Error Handling
The application includes robust error handling to provide informative message boxes in case of failures.

Common Errors
Failed to create window: Ensure your system meets the prerequisites.

Software not found: Verify the software name and try again.

Contributing
We welcome contributions! Please follow these guidelines:

Fork the repository:

Create your branch: git checkout -b feature/my-new-feature

Commit your changes:

git commit -am 'Add some feature'

Push to the branch:

git push origin feature/my-new-feature

Create a new Pull Request.

License
This project is licensed under the MIT License. See the LICENSE file for details.

Authors
Jonathan Harrison