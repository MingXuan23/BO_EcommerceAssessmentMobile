# E-Commerce Mobile Application

An e-commerce mobile application developed using **.NET MAUI**.

## 📱 Demo

### Demo Video
Watch the application demo on YouTube:

[Demo Video](https://youtube.com/shorts/42QMbiJ9s10?feature=share)

### APK
You can download the Android APK directly from this repository:

[Download APK](https://github.com/MingXuan23/BO_EcommerceAssessmentMobile/blob/master/EcommerceAssessment/com.companyname.ecommerceassessment.apk)

## 🛠️ Running the Project Locally

If you want to manually run the application using **Visual Studio**, follow the steps below.

### Prerequisites

- Visual Studio with **.NET MAUI** workload installed
- Android SDK and emulator/device configured
- Required API credentials

### 1. Configure Environment Variables

Locate the template configuration file named `env copy.cs` in the project root.

Create a copy of the file and rename it to:

```text
env.cs
```

### 2. Configure API Credentials

Open the newly created `env.cs` file and fill in all required configuration values, including the necessary **API credentials and keys**.

> **Note:** Do not commit `env.cs` to the repository if it contains private credentials or API keys.

### 3. Build and Run the Application

After configuring the environment variables:

1. Open the solution in **Visual Studio**.
2. Restore the required NuGet packages.
3. Select an Android emulator or connected Android device.
4. Build the project.
5. Run the application.
