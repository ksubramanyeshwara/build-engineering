# Build Tools for DevOps Engineers

## Java

## Dependencies

Dependencies are the external libraries utilized within a project. To manage these dependencies effectively:

- A dedicated file maintains comprehensive details about all libraries used in the project
- This file serves as the central reference point for dependency management

---

## Identifying Java Projects: The pom.xml File

Java projects using Maven are identified by the presence of a **pom.xml** file. This file contains multiple sections, each providing specific information:

- **Metadata**: Project identification and descriptive information
- **Tools and Version**: Build tool configurations and version specifications
- **Libraries**: Dependency declarations and library references

---

## Building Java Applications

Source code cannot be executed directly. The project must first be built to generate an executable file. **Maven** is the build tool used for this process.

### Package Types

Maven generates two types of packages:

- **JAR (Java Archive)**: Used for standalone applications
  - Execution command: `java -jar xyz.jar`
- **WAR (Web Archive)**: Used for web applications
  - Requires a server setup for deployment

**Important Note**: In pom.xml, if packaging type is not specified, JAR is used by default. WAR packaging must be explicitly declared.

---

## Maven Lifecycle

The Maven build lifecycle consists of six sequential phases:

1. **Clean**: Removes the target folder to ensure a fresh build
2. **Compile**: Validates syntax and compiles source code to generate class files
3. **Test**: Executes all test cases
4. **Package**: Generates the JAR or WAR file (referred to as the artifact)
5. **Install**: Places the JAR or WAR file in the local repository
6. **Deploy**: Publishes the JAR or WAR file to a remote repository (such as Nexus or JFrog)

---

## Maven Commands

### Basic Commands

- `mvn clean`
- `mvn compile`
- `mvn test`
- `mvn package`
- `mvn install`
- `mvn deploy`

**Prerequisites**: Commands must be executed in the directory containing the pom.xml file.

**Command Hierarchy**: In Maven's command hierarchy, executing a later command automatically triggers all previous commands in the lifecycle.

### Command Behavior and Outputs

- Running Maven commands creates a **target** folder in the project directory
- Maven downloads all dependencies specified in pom.xml from Maven Central Repository
- Downloaded dependencies are stored in the local repository directory called **.m2**

### Combined Commands

- `mvn clean compile`: Deletes the target folder first, then compiles the source code

### Skipping Tests

To bypass test execution during the build process, use either:

- `mvn package -DskipTests`
- `mvn package -Dmaven.test.skip=true`

---

## Remote Repository Deployment Configuration

### Distribution Management

To deploy artifacts to a remote repository (Nexus or JFrog), add the following configuration to your pom.xml:

```xml
<distributionManagement>
  <repository>
    <id>maven-releases</id>
    <url>http://13.127.177.61:8081/repository/maven-releases/</url>
  </repository>
  <snapshotRepository>
    <id>maven-snapshots</id>
    <url>http://13.127.177.61:8081/repository/maven-snapshots/</url>
  </snapshotRepository>
</distributionManagement>
```

### Credentials Configuration

- The **settings.xml** file is used to configure Maven settings, including authentication credentials
- This file is located in the Maven home directory
- Use settings.xml to securely store repository access credentials
