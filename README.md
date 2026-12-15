# Catpoint Security System

A Java-based home security application that monitors sensors, manages alarm states, and detects cats using image recognition.

The Catpoint Security System provides a graphical interface to manage security sensors, control arming modes, monitor alarm conditions, and process camera images for cat detection.

## 🚀 Features

- **Sensor Management:** Add, remove, and monitor door, window, and motion sensors.
- **Alarm Management:** Automatically manage alarm states based on sensor activity.
- **Arming Modes:** Supports Disarmed, Armed Home, and Armed Away modes.
- **Cat Detection:** Processes camera images to identify cats.
- **Image Recognition:** Integrates AWS Rekognition for image label detection.
- **Graphical User Interface:** Built using Java Swing and MigLayout.
- **Status Notifications:** Notifies registered listeners when alarm or sensor states change.
- **Data Persistence:** Stores sensor and security information using Java Preferences.
- **Unit Testing:** Uses JUnit 5 and Mockito to test application functionality.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Core application development |
| Maven | Build and dependency management |
| Java Swing | Graphical user interface |
| AWS Rekognition | Image recognition |
| AWS SDK v2 | AWS service integration |
| Google Guava | Utility and collection support |
| Gson | JSON serialization |
| JUnit 5 | Unit testing |
| Mockito | Mocking dependencies |
| MigLayout | GUI layout management |

## 📂 Project Structure

```text
Catpoint-Security-System/
│
└── catpoint-parent/
    │
    ├── pom.xml
    │
    ├── Image/
    │   ├── pom.xml
    │   └── src/main/java/
    │       └── com/udacity/catpoint/image/
    │           └── service/
    │               ├── AwsImageService.java
    │               ├── FakeImageService.java
    │               └── ImageService.java
    │
    └── Security/
        ├── pom.xml
        └── src/
            ├── main/java/
            │   └── com/udacity/catpoint/security/
            │       ├── application/
            │       │   ├── CatpointApp.java
            │       │   ├── CatpointGui.java
            │       │   ├── ControlPanel.java
            │       │   ├── DisplayPanel.java
            │       │   ├── ImagePanel.java
            │       │   └── SensorPanel.java
            │       │
            │       ├── data/
            │       │   ├── AlarmStatus.java
            │       │   ├── ArmingStatus.java
            │       │   ├── Sensor.java
            │       │   ├── SensorType.java
            │       │   └── SecurityRepository.java
            │       │
            │       └── service/
            │           ├── SecurityService.java
            │           └── StyleService.java
            │
            └── test/java/
                └── com/udacity/catpoint/security/
                    └── service/
                        └── SecurityServiceTest.java
```

## ⚙️ Prerequisites

Make sure you have installed:

- Java JDK 17
- Apache Maven
- IntelliJ IDEA or another Java IDE
- Git

## 📥 Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project root:

```bash
cd Catpoint-Security-System/catpoint-parent
```

## 🔨 Build the Project

Run the following Maven command:

```bash
mvn clean install
```

This builds both Image and Security modules and resolves the required dependencies.

## ▶️ Run the Application

After successfully building the project, execute:

```bash
java -jar Security/target/Security-1.0-SNAPSHOT-jar-with-dependencies.jar
```

The Catpoint graphical user interface will launch.

## 🔐 Security Application Components

### 1. Sensor Management

The application supports three sensor types:

- Door
- Window
- Motion

Sensors can be activated or deactivated through the graphical interface.

### 2. Alarm Management

The application supports three alarm states:

| Alarm State | Description |
|---|---|
| NO_ALARM | No security threat detected |
| PENDING_ALARM | A sensor has been activated |
| ALARM | Security alert triggered |

### 3. Arming Modes

- DISARMED
- ARMED_HOME
- ARMED_AWAY

The application changes its behavior according to the selected security mode.

### 4. Image Recognition

The Image module provides an ImageService interface with two implementations:

- **AwsImageService:** Uses AWS Rekognition to identify image labels and detect cats.
- **FakeImageService:** Provides a simulated image detection implementation for development and testing.

## ☁️ AWS Rekognition Configuration

To use AWS image recognition, configure the following properties in:

`Image/src/main/resources/config.properties`

```properties
aws.id=YOUR_AWS_ACCESS_KEY
aws.secret=YOUR_AWS_SECRET_KEY
aws.region=YOUR_AWS_REGION
```

Use valid AWS credentials and never commit real access keys or secrets to GitHub.

The default GUI currently uses FakeImageService, so AWS credentials are not required for that default execution path.

## 🧪 Running Unit Tests

Run all tests from the project root:

```bash
mvn test
```

The project uses:

- JUnit 5 for test execution.
- Mockito for mocking dependencies.
- Parameterized tests for testing different application states.

## 🎯 Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Object-Oriented Programming in Java.
- Interfaces and implementation classes.
- Java Swing GUI development.
- Event-driven programming.
- Exception handling.
- Dependency separation and modular design.
- Unit testing using JUnit 5.
- Mocking using Mockito.
- AWS SDK integration.
- Image processing and recognition.
- Maven multi-module project management.

## 👨‍💻 Author

**Vaishnav**

Java Developer | Backend Development | Java | Maven | Spring Boot

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
