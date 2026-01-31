# erp-appium
ERP Appium Hybrid Automation Framework
A CI-ready, scalable, hybrid mobile automation framework designed for ERP applications using Appium, Java, Maven, TestNG, Cucumber, Page Object Model, Allure, Git, Docker, and CI/CD pipelines.
This framework is built with parallel execution, multi-device support, zero hardcoding, and enterprise standards in mind.
________________________________________
🚀 Key Features
•	✅ Appium-based mobile automation (Android / iOS)
•	✅ Hybrid framework (POM + BDD + Data-driven)
•	✅ Thread-safe DriverFactory using ThreadLocal
•	✅ No hardcoded values (config files + CI overrides)
•	✅ Parallel execution (multi-thread & multi-device)
•	✅ CI/CD integration (GitHub Actions / GitLab / Jenkins)
•	✅ Dockerized Appium Grid support
•	✅ Allure reporting & Log4j logging
•	✅ ERP-grade security & best practices
________________________________________
🧱 Technology Stack
Layer	Tools
Language	Java
Build Tool	Maven
Mobile Automation	Appium
Test Framework	TestNG / JUnit
BDD	Cucumber
Design Pattern	Page Object Model
Reporting	Allure
Logging	Log4j2
CI/CD	GitHub Actions, GitLab CI, Jenkins
Containerization	Docker
Version Control	Git
________________________________________
📁 Project Structure
erp-appium-framework
│
├── src/main/java
│   ├── base
│   │   ├── BaseTest.java
│   │   ├── DriverFactory.java
│   │   └── CapabilityFactory.java
│   │
│   ├── pages
│   │   ├── LoginPage.java
│   │   └── DashboardPage.java
│   │
│   ├── utils
│   │   ├── ConfigReader.java
│   │   ├── WaitUtils.java
│   │   └── Log.java
│
├── src/test/java
│   ├── runners
│   │   └── TestRunner.java
│   ├── stepdefinitions
│   │   └── LoginSteps.java
│   └── tests
│       └── LoginTest.java
│
├── src/test/resources
│   ├── features
│   │   └── login.feature
│   ├── config
│   │   ├── android.properties
│   │   └── ios.properties
│   └── log4j2.xml
│
├── docker-compose.yml
├── Jenkinsfile
├── .gitlab-ci.yml
├── .github/workflows/appium-ci.yml
├── pom.xml
└── README.md
________________________________________
⚙️ Configuration Management (No Hardcoding)
Android Configuration
src/test/resources/config/android.properties
platformName=Android
platformVersion=13
deviceName=Pixel_6
automationName=UiAutomator2
udid=emulator-5554
appPackage=com.erp.app
appActivity=com.erp.app.MainActivity
CI Override Example
mvn clean test -Dplatform=android -Dudid=emulator-5556 -DdeviceName=Pixel_7
________________________________________
🧵 Thread-Safe Driver Management
•	Uses ThreadLocal
•	Each thread = isolated driver instance
•	Safe for parallel execution
Driver Initialization Flow
CI Parameters
   ↓
System.getProperty()
   ↓
ConfigReader
   ↓
CapabilityFactory
   ↓
ThreadLocal DriverFactory
________________________________________
🔀 Parallel Execution Strategy
Level	Technique
TestNG	parallel=“tests”
Appium	ThreadLocal Driver
CI	Matrix strategy
Docker	Multiple Appium servers
________________________________________
🧪 Test Execution
Local Execution
mvn clean test
Parallel Execution via TestNG
<suite parallel="tests" thread-count="2">
________________________________________
📊 Reporting & Logging
Allure Report
mvn clean test
allure serve allure-results
Logging
•	Implemented using Log4j2
•	Console + file logging supported
________________________________________
🐳 Dockerized Appium Grid
Start Appium Servers
docker-compose up -d
Sample docker-compose.yml
services:
  appium1:
    image: appium/appium
    ports:
      - "4723:4723"
  appium2:
    image: appium/appium
    ports:
      - "4725:4725"
________________________________________
🔁 CI/CD Integration
GitHub Actions
•	Triggered on push / PR
•	Parallel execution using matrix
•	Allure artifacts uploaded
GitLab CI
stages:
  - test

android_tests:
  stage: test
  script:
    - mvn clean test
Jenkins
•	Webhook-triggered builds
•	Maven execution
•	Allure report publishing
________________________________________
🔐 Security Best Practices
•	❌ No credentials in code
•	✅ Secrets stored in CI environment
•	✅ .gitignore enforced
target/
allure-results/
*.log
________________________________________
📘 Ready Summary
Designed a CI-driven hybrid Appium framework with ThreadLocal DriverFactory, externalized configurations, parallel multi-device execution, Dockerized Appium servers, and automated Git-based pipelines with Allure reporting.
________________________________________
📌 Future Enhancements
•	Device farm integration (BrowserStack / SauceLabs)
•	Retry mechanism for flaky tests
•	Appium Grid with Kubernetes
•	Performance & security testing hooks
________________________________________
👨‍💻 Author
Automation Engineer – ERP Mobile Testing
________________________________________
⭐ If this framework helps you, give the repo a star and feel free to extend it!
