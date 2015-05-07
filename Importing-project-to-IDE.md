### _Page in progress_


***

# IntelliJ IDEA
1. Install the [Android SDK Tools](https://developer.android.com/sdk/index.html)
2. Add from the Android SDK Tools (with the SDK Manager) API version X (I've tested X=17, X=21 and X=22) and the Android SDK build tools 20
3. Clone the repository to your local computer
4. Run from the commandline:
`$ .\gradlew idea`
5. Import the project as a gradle project in IntelliJ IDEA.
6. Install Java JDK SE 7. Verify that in the project properties ('File' -> 'project structure' in IntelliJ), the accomplice level is 1.7 and the sdk used for the project is JDK 7 for each module except for Android which should use Android SDK APIs tool (e.g.)  21.



# Eclipse
1. Follow the instructions [here](https://github.com/libgdx/libgdx/wiki/Setting-up-your-Development-Environment-%28Eclipse%2C-Intellij-IDEA%2C-NetBeans%29)