Java-based wrapper framework for Appium that enables automated testing of mobile applications across Android and iOS platforms.

## Overview

This framework provides a structured approach to mobile test automation using Appium with Java. It supports testing on both real devices and emulators, offering enhanced capabilities beyond standard Appium implementations.

## Key Features

- **Cross-Platform Support**: Android and iOS testing on real devices and emulators
- **Cloud Integration**: Compatible with BrowserStack, SauceLabs, TestingBot, and other cloud solutions
- **Parallel Execution**: Support for parallel and sequential test execution
- **Runtime Server Management**: Start and stop Appium server programmatically
- **Video Recording**: Capture test execution videos on Android and iOS
- **Enhanced Reporting**: Comprehensive event logging and screenshot capabilities
- **Page Object Model**: Enforces structured test architecture
- **Clipboard Access**: Read device clipboard content during tests

## Quick Start

### Prerequisites

- Java 8 or higher
- Maven
- Appium server
- Android SDK / Xcode

### Installation

Add the dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.github.wasiqb.coteafs</groupId>
    <artifactId>appium</artifactId>
    <version>4.2.0</version>
</dependency>
```

### Basic Configuration

Create a configuration file for your test settings:

```yaml
server:
  host: localhost
  port: 4723
  logLevel: info

android:
  deviceName: Android_Device
  platformVersion: 11.0
  app: /path/to/app.apk

playback:
  delay: 1000
  screenshotOnError: true
```

### Sample Test Structure

```java
public class LoginTest extends TestSetup {
    @Test
    public void testUserLogin() {
        LoginActivity login = new LoginActivity(getDevice());
        login.addCredentials("username", "password")
             .submit();
        
        Assertions.verifyElementExists("dashboard");
    }
}
```

## Framework Architecture

### Activity Classes

```java
public class LoginActivity extends DeviceActivity {
    public LoginActivity(Device device) {
        super(device);
    }
    
    public LoginActivity addCredentials(String user, String pass) {
        onElement("username").enterText(user);
        onElement("password").enterText(pass);
        return this;
    }
    
    public void submit() {
        onElement("loginButton").click();
    }
}
```

### Test Configuration

Framework settings are managed through YAML configuration files:

- Device capabilities
- Server settings
- Playback delays
- Screenshot preferences
- Parallel execution settings

## Advanced Features

### Parallel Execution

Configure parallel test execution across multiple devices:

```java
@Test
@Parameters({"device-name"})
public void parallelTest(String deviceName) {
    // Test logic for specific device
}
```

### Cloud Testing

Execute tests on cloud platforms:

```yaml
cloud:
  provider: browserstack
  user: ${BROWSERSTACK_USER}
  key: ${BROWSERSTACK_KEY}
  capabilities:
    project: "Mobile App Tests"
    build: "Regression Suite"
```

### Error Handling

Framework provides meaningful error messages and automatic screenshot capture on test failures.

## Getting Help

- Check existing documentation and issue tracker
- Review sample tests in the repository
- Examine closed issues for similar problems
