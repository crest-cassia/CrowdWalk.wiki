# Requirements
- [Oracle Java SE JDK 17](https://www.oracle.com/jp/java/technologies/downloads/#jdk17-windows)
> You should set `JAVA_HOME` as `C:\path\to\jdk-17_windows-x64_bin\jdk-17.version` to the environment variable of Windows.
- [Git](https://gitforwindows.org/)
> Git is needed to run `gradlew`.
> You can set the defaults as options in the installation.

# Build CrowdWalk
```
.\gradlew build
```

# Run
You can use `quickstart.bat` to run CrowdWalk after the building.
The arguments are the same as `quickstart.sh`.
```
quickstart.bat
```
