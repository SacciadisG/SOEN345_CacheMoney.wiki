# Professional Tools Used  

## CI/CD Tools 

Our team utilized GitHub Actions to implement our continuous integration and continuous deployment pipeline. This pipeline was used to automatically build our project and run its test suites on each push and pull request, which ensured that the new changes did not introduce any regressions or break in previously existing functionalities. Furthermore, we integrated CodeCov into our pipeline to measure our project code coverage to help us measure and quantify the completeness of our test suites. This helped us reinforce our codebase and reduce technical debt. 

## Collaboration Tools and Version Control 

For communication between team members, our team mainly used the platform called Discord. This tool allowed us to communicate rapidly and efficiently, assign tasks, and discuss the project’s sprints. This platform was used extensively during sprint planning and during our occasional meetings to properly adjust the workload between team members. 

To collaborate on the project’s development, we utilized GitHub, which also served as the primary version control system. All the developed code was managed through a shared repository, where our workflow was spread through branches, pull requests, and issue tracking. GitHub Issues was used to represent user stories and feature requirements to ensure that features were traced alongside code changes. 

## IDE and Development Environment 

The team used Android Studio as the main IDE for development. Android Studio provided built-in support for Android application development, including debugging tools, emulators, and Gradle integration. This allowed for efficient development, testing, and deployment of features within a consistent environment. 

## Testing Tools 

A lot of emphasis was put into software testing for our project to ensure that our application stays robust and reliable. For unit testing and integration testing, we used JUnit and Mockito to validate our methods and simulate dependencies, and we used Espresso to automate the interaction-based tests on our Android interface. Espresso also allowed us to do a certain level of integration testing by verifying interactions between UI components and application logic. 

For system testing, our team made end-to-end tests using Maestro. It is used to simulate user workflows by doing the same actions that an actual user would do on our application, such as navigating through screens and interacting with user interface elements. These tests will help us validate the system, wrapping the user interface components with the backend logic, and making sure the application meets the functional requirements.