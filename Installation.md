# Setup
Pre-requisites for Setting Up the Project on a Local Machine:

## 1. Node Installation:
Use nvm to install node

## 2. Yarn Installation:

Yarn must be installed on your machine.
If Yarn is not installed, follow these steps:
a. Go to the official website: Yarn Installation Guide.
b. Copy and run the command: npm install --global yarn.
c. To verify if Yarn is installed successfully, run the command: yarn --version.

Note for Windows users: After installing Yarn, follow these additional steps to avoid potential problems during the project setup:

Open PowerShell as an administrator.
Run the following commands:
a. Get-ExecutionPolicy
b. Set-ExecutionPolicy RemoteSigned

## 3. Project Setup Steps:
Clone the GitHub Repository:
Copy the Git clone URL from the GitHub repository.
Open your terminal or command prompt.
Navigate to the desired directory where you want to clone the repository.
Run the following command: git clone [paste the Git clone URL here]

## 4. Install Nx globally into your machine.
To install Nx  - run following command: npm install --global nx
Also install Nx  VS-code extenstion.

## 5. Install Project Dependencies:
After cloning the repository, navigate to the project directory in your terminal or command prompt.
Run the following command to install the project dependencies using Yarn: yarn

## 6. Run the Project Locally:
Once the dependencies are installed, run the following command to start the project on your local machine: nx run builder-sample:serve:development
