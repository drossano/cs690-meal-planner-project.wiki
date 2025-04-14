This document is about how to replicate the development environment for this project.
# SDKs & Tools
*   Install [.NET SDK Version 8](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks)
* Install [Git](https://git-scm.com/)

# Clone the repo
* Run the following command to clone the repo

    ` git clone https://github.com/drossano/cs690-meal-planner-project`

# Testing

* Change directory into the solution
    
    `cd MeaPlannerProject`

* Run the test command
    
    `dotnet test` 
* If you can see the tests passing, you successfully have cloned the development environment.
# Running

* Open the project directory and change directory into the solution

    `cd MealPlannerProject`
* Change directory to the project
    
    `cd MealPlanner`
* Run the project
    
    `dotnet run`

# Development

* The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:

    * Create a branch
    * Make your changes
    * Test locally and make sure they pass
    * Commit/push your branch
    * Create a pull request
# Making a release

* Inside the solution 

    `dotnet publish`

* Zip your release files

    `zip -r MealPlannerProject.zip`

* Create a new release in GitHub with the appropriate version number and notes