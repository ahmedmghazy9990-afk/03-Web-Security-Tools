# 🛡️ Burp Suite — Complete Installation, Configuration & Usage Guide



<p align="center">

  **A Comprehensive Practical Guide to Web Application & API Penetration Testing**

  *From Initial Installation and Browser Configuration to Understanding the Complete Burp Suite Toolkit*

</p>

---

<p align="center">

  ![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Professional-orange?style=for-the-badge&logo=portswigger&logoColor=white)
  ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge)
  ![Domain](https://img.shields.io/badge/Focus-Web%20%26%20API%20Security-red?style=for-the-badge)
  ![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success?style=for-the-badge)

</p>

> **Documentation Purpose:** This guide provides a detailed introduction to installing, configuring, and using Burp Suite. It explains the purpose of its major components, their roles in a penetration testing workflow, and the differences between Community and Professional editions.

---

# 📑 Table of Contents

- [01. Introduction](#-01-introduction)
- [02. Understanding the Burp Suite Workflow](#-02-understanding-the-burp-suite-workflow)
- [03. System Requirements](#-03-system-requirements)
- [04. Downloading Burp Suite](#-04-downloading-burp-suite)
- [05. Installing Burp Suite on Windows](#-05-installing-burp-suite-on-windows)
- [06. Understanding the First Launch](#-06-understanding-the-first-launch)
- [07. Understanding Burp Suite Projects](#-07-understanding-burp-suite-projects)
- [08. Browser Integration](#-08-browser-integration)
- [09. Configuring FoxyProxy](#-09-configuring-foxyproxy)
- [10. Understanding Burp Proxy Listeners](#-10-understanding-burp-proxy-listeners)
- [11. Installing the Burp CA Certificate](#-11-installing-the-burp-ca-certificate)
- [12. Verifying the Configuration](#-12-verifying-the-configuration)
- [13. Understanding the Burp Suite Interface](#-13-understanding-the-burp-suite-interface)
- [14. Understanding the Main Tools](#-14-understanding-the-main-tools)
  - [14.1 Dashboard](#141--dashboard)
  - [14.2 Target](#142--target)
  - [14.3 Proxy](#143--proxy)
  - [14.4 Logger](#144--logger)
  - [14.5 Repeater](#145--repeater)
  - [14.6 Intruder](#146--intruder)
  - [14.7 Collaborator](#147--collaborator)
  - [14.8 Decoder](#148--decoder)
  - [14.9 Comparer](#149--comparer)
  - [14.10 Sequencer](#1410--sequencer)
  - [14.11 Organizer](#1411--organizer)
  - [14.12 Scanner](#1412--scanner)
  - [14.13 Extensions](#1413--extensions)
  - [14.14 Additional Tools](#1414--additional-tools)
- [15. Understanding HTTP Requests and Responses](#-15-understanding-http-requests-and-responses)
- [16. Understanding the Main Burp Suite Workflow](#-16-understanding-the-main-burp-suite-workflow)
- [17. Burp Suite Community vs Professional](#-17-burp-suite-community-vs-professional)
- [18. Essential Configuration and Settings](#-18-essential-configuration-and-settings)
- [19. Common Problems and Troubleshooting](#-19-common-problems-and-troubleshooting)
- [20. Security Considerations and Best Practices](#-20-security-considerations-and-best-practices)
- [21. Final Overview](#-21-final-overview)

---

# 🚀 01. Introduction

## 1.1 What Is Burp Suite?

**Burp Suite** is an integrated web application security testing platform developed by PortSwigger.

It is widely used by:

- Web Application Penetration Testers.
- API Penetration Testers.
- Bug Bounty Hunters.
- Application Security Engineers.
- Security Researchers.
- Red Team Operators.

Burp Suite provides a collection of specialized tools that work together to help security professionals understand how web applications communicate, inspect HTTP and HTTPS traffic, modify requests, analyze responses, and investigate potential security vulnerabilities.

Rather than relying on a single testing feature, Burp Suite combines multiple tools into one environment.

This makes it possible to move from discovering an application endpoint to analyzing its behavior and investigating potential vulnerabilities without constantly switching between unrelated applications.

### Why Is Burp Suite Important?

When interacting with a web application, the browser and the server continuously exchange HTTP requests and responses.

For example, when a user logs into a website:

1. The user opens the login page.
2. The browser sends an HTTP request to the application.
3. The application receives the request.
4. The server processes the submitted credentials.
5. The server returns an HTTP response.
6. The browser displays the result.

From a normal user's perspective, this process happens automatically.

However, from a penetration tester's perspective, every request and response contains valuable information that can be investigated.

Questions a tester might ask include:

- What parameters are being sent to the server?
- How is the application handling authentication?
- Are session tokens being transmitted securely?
- Can a request be modified?
- Does the server validate user-supplied input?
- Does the application enforce authorization correctly?
- How does the application respond to unexpected input?
- Are sensitive values exposed in HTTP responses?
- Does the API properly validate requests?

Burp Suite helps answer these questions by providing direct visibility into application traffic.

## 1.2 What Can Burp Suite Be Used For?

Burp Suite supports several important security testing activities.

| Testing Activity | Description |
|---|---|
| HTTP Traffic Inspection | Inspect requests and responses exchanged between a browser and a web application. |
| Request Manipulation | Modify HTTP methods, headers, parameters, cookies, and request bodies. |
| Authentication Testing | Investigate login mechanisms, authentication flows, and session handling. |
| Authorization Testing | Examine how applications enforce access control. |
| Input Validation Testing | Investigate how applications process user-controlled input. |
| API Security Testing | Inspect and manipulate REST, GraphQL, and other HTTP-based API traffic. |
| Vulnerability Investigation | Examine application behavior to identify potential security weaknesses. |
| Automated Testing | Use automated tools to support vulnerability discovery. |
| Attack Surface Mapping | Build an understanding of the application's accessible functionality and endpoints. |
| Session Analysis | Examine session tokens and related authentication data. |

Burp Suite does not automatically guarantee that an application is secure or insecure. It is a testing platform that provides the tools needed to investigate application behavior.

The tester must understand what they are testing, interpret the results, and validate any suspected vulnerability.

## 1.3 Why Do Penetration Testers Prefer Burp Suite?

Burp Suite is particularly useful because it combines manual testing and automated testing within a unified environment.

### 1. Centralized Testing Environment

Instead of using separate applications for every testing activity, Burp Suite brings many essential tools together.

For example:

- Proxy captures an HTTP request.
- Repeater allows the tester to modify and resend it.
- Intruder performs customized automated request testing.
- Decoder helps inspect encoded data.
- Comparer identifies differences between responses.
- Sequencer analyzes the randomness of tokens.
- Scanner automates parts of vulnerability discovery in Professional Edition.

The tools are interconnected, allowing requests and other data to move between them.

### 2. Complete Visibility Into HTTP Traffic

One of the most important advantages is the ability to inspect the communication between the client and server.

A tester can investigate:

- Request methods.
- Request paths.
- Query parameters.
- Headers.
- Cookies.
- Authentication tokens.
- Request bodies.
- Response status codes.
- Response headers.
- Response bodies.

This visibility is extremely important when testing complex web applications and APIs.

### 3. Powerful Manual Testing Capabilities

Automated tools cannot replace a tester's understanding of application logic.

Burp Suite provides tools such as Repeater that allow testers to investigate individual requests, change values, and compare application responses.

This is particularly useful when testing business logic and authorization behavior.

### 4. Automated Security Testing

Professional Edition includes Burp Scanner, which can crawl web applications and audit them for numerous vulnerability types.

Automation can help identify potential issues and reduce the amount of repetitive manual work.

However, automated findings still require interpretation and validation.

### 5. Extensibility

Burp Suite supports extensions that can add functionality, integrate additional testing capabilities, and customize existing workflows.

This allows testers to adapt Burp Suite to different applications and testing requirements.

## 1.4 Is Burp Suite Only for Web Applications?

No.

Although Burp Suite is primarily known as a web application security testing platform, it is also highly relevant to API penetration testing.

Most HTTP-based APIs communicate through requests and responses, which makes Burp Suite useful for inspecting and manipulating API traffic.

Examples include:

- REST APIs.
- GraphQL APIs.
- JSON-based APIs.
- Authentication endpoints.
- Mobile application backends.
- HTTP-based microservices.

For API testing, Burp Suite can help investigate:

- API endpoints.
- HTTP methods.
- Request headers.
- Authorization headers.
- Bearer tokens.
- JSON request bodies.
- Query parameters.
- API responses.
- Authentication and authorization behavior.

The same fundamental testing workflow applies:

**Capture → Inspect → Modify → Resend → Analyze → Validate.**

---

# ⚙️ 02. Understanding the Burp Suite Workflow

Before installing and configuring Burp Suite, it is important to understand its basic operating principle.

## 2.1 What Is a Proxy?

A **Proxy Server** is an intermediary that receives network requests from a client and forwards them to another server.

In a normal browsing session, the communication looks like this:

```text
       Browser
          |
          |
          v
    Target Website
          |
          |
          v
       Response
          |
          |
          v
       Browser
```

The browser communicates directly with the target website.

When Burp Suite is introduced, the communication changes.

Burp Suite acts as an intermediary between the browser and the target application.

```text
       Browser
          |
          |
          v
    Burp Suite Proxy
          |
          |  Inspect
          |  Intercept
          |  Modify
          |
          v
    Target Application
          |
          |
          v
    Burp Suite Proxy
          |
          |
          v
       Browser
```

Instead of sending requests directly to the target, the browser sends them to Burp Suite first.

Burp then forwards the requests to the target application and receives the corresponding responses.

This gives the tester the opportunity to inspect and manipulate traffic.

## 2.2 How Does Burp Suite Work as an Intercepting Proxy?

Burp Proxy operates as a Man-in-the-Middle (MITM) proxy between the browser and the target application.

The term MITM describes a communication arrangement in which an intermediary sits between two endpoints and can inspect the traffic passing through it.

In an authorized testing environment, Burp uses this position to provide visibility into application communications.

Consider the following example.

A user opens:

```http
https://example.com/login
```

The browser generates an HTTP request similar to:

```http
GET /login HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

Instead of immediately reaching the target server, the request passes through Burp Proxy.

The tester can inspect the request and decide whether to:

- Forward it unchanged.
- Modify its contents.
- Drop it.
- Send it to another Burp tool for further investigation.

The same concept applies to server responses.

## 2.3 What Happens When Interception Is Enabled?

When the interception feature is enabled in Burp Proxy:

1. The browser sends a request.
2. Burp receives the request.
3. Burp pauses the request.
4. The tester inspects the request.
5. The tester can modify it if necessary.
6. The tester clicks Forward.
7. Burp sends the request to the target.
8. The target returns a response.
9. Burp processes the response and the browser receives it.

If interception is disabled, Burp can still record and analyze traffic through its HTTP history, but it does not pause every request for manual approval.

> **Important:** Interception and traffic logging are different concepts. Disabling interception does not mean Burp stops working as a proxy.

## 2.4 Understanding HTTPS Interception

HTTPS protects communication using TLS encryption.

Without an authorized inspection mechanism, an intermediary cannot simply read the encrypted application data as ordinary HTTP text.

Burp solves this problem using its own Certificate Authority (CA).

When a browser trusts Burp's CA certificate, Burp can establish separate TLS connections with the browser and the destination server.

Conceptually:

```text
Browser
   |
   | TLS connection
   |
   v
Burp Suite
   |
   | TLS connection
   |
   v
Target Server
```

Burp decrypts the traffic within its testing environment so that it can inspect HTTP messages, then forwards the appropriate traffic through the other connection.

This is why the Burp CA certificate is important when using an external browser.

The certificate is not a tool for bypassing arbitrary security protections. It establishes trust in the local testing proxy.

---

# 💻 03. System Requirements

Before downloading Burp Suite, make sure that your machine can run it comfortably.

The required resources depend on the type of testing you intend to perform.

For example, capturing ordinary HTTP traffic requires fewer resources than running several automated scans simultaneously.

## 3.1 Hardware Requirements

The following figures are the requirements published by PortSwigger for the desktop editions.

| Configuration | CPU | RAM | Intended Usage |
|---|---:|---:|---|
| Minimum | 2 cores | 4 GB | Basic proxying and simple Intruder attacks |
| Recommended | 2 cores | 16 GB | General-purpose testing |
| Advanced | 4 cores | 32 GB | Complex Intruder attacks and larger automated scans |

### Storage Requirements

| Item | Recommended Free Space |
|---|---:|
| Basic Installation | 1 GB |
| Per Project File | 2 GB |

Project files can become considerably larger depending on the amount of captured traffic, scan results, and stored testing data.

## 3.2 Supported Operating Systems

Burp Suite supports the following operating systems and architectures:

- Windows Intel 64-bit.
- Windows ARM64.
- Linux Intel 64-bit.
- Linux ARM64.
- macOS Intel 64-bit.
- macOS Apple Silicon.

The embedded Burp browser also has additional compatibility requirements.

For example, certain older Windows versions are not supported by the embedded browser.

> **Recommendation:** For a general-purpose penetration testing workstation, 16 GB of RAM is a good starting point, especially when running Burp alongside a browser, development tools, and other security applications.

---

# 📥 04. Downloading Burp Suite

Burp Suite is developed and distributed by PortSwigger.

Always obtain the installer from the official website.

## 4.1 Official Download Page

Visit:

https://portswigger.net/burp/downloads

This is the official download page for Burp Suite.

The page provides installers for supported operating systems and architectures.

## 4.2 Understanding the Available Editions

For desktop testing, the two main editions are:

### 🆓 Burp Suite Community Edition

Community Edition is the free edition of Burp Suite.

It provides the essential manual testing toolkit, making it useful for:

- Learning web security.
- Understanding HTTP requests and responses.
- Manual penetration testing.
- Practicing with Repeater.
- Inspecting traffic using Proxy.
- Working with supported extensions.

It is particularly useful for people who are starting their journey in web application security.

### 💎 Burp Suite Professional

Professional Edition is the paid desktop edition.

It includes the core manual testing functionality along with additional capabilities designed to make penetration testing more efficient.

Its major capabilities include:

- Automated vulnerability scanning.
- Advanced crawling and auditing.
- More efficient Intruder testing.
- Burp Collaborator.
- Advanced testing workflows.
- Scan reporting.
- Additional automation and project capabilities.

Professional Edition is particularly useful for security professionals who perform regular penetration testing and bug bounty assessments.

## 4.3 Important Installer Change

Starting with Burp Suite version 2026.4, PortSwigger introduced a unified installer for Community and Professional editions.

This means you no longer need to think of the two editions as completely separate installer products.

The installer is shared, while the selected edition determines the available licensed functionality.

If you have an active Professional subscription, you can activate it using your license.

If you do not have a Professional license, you can use Community Edition.

## 4.4 Choosing the Correct Download

For Windows:

1. Open the official downloads page.
2. Find the Windows download options.
3. Identify your system architecture.
4. Select Windows x64 if your machine uses an Intel or AMD 64-bit processor.
5. Select Windows ARM64 if your device uses the supported ARM architecture.
6. Download the installer.

For macOS and Linux, select the corresponding installer for your operating system and architecture.

> **Security Tip:** Download Burp Suite only from PortSwigger's official website. Avoid unofficial installers or modified versions.

## 4.5 Checking the Latest Version

PortSwigger maintains an official release history:

https://portswigger.net/burp/releases

At the time this documentation was prepared:

- Product: Burp Suite Professional / Community.
- Version: 2026.11.3.
- Release date: 25 November 2026.

The release page should always be checked again before downloading because newer releases may become available.

---

# 🖥️ 05. Installing Burp Suite on Windows

After downloading the Windows installer, follow these steps.

### Step 1 — Locate the Installer

Open your Downloads folder and locate the downloaded Burp Suite installer.

The installer will normally have an `.exe` extension.

### Step 2 — Run the Installer

Double-click the installer to start the installation process.

If Windows displays a security confirmation, verify that the file came from the official PortSwigger download page before proceeding.

### Step 3 — Follow the Installation Wizard

The installation wizard guides you through the installation process.

Follow the displayed instructions and select the installation location if prompted.

### Step 4 — Complete Installation

Wait until the installation process finishes.

After installation, launch Burp Suite from the Start menu or its desktop shortcut.

### Step 5 — Confirm the Application Opens

You should now see the initial Burp Suite startup screen.

The application is installed, but it still needs to be initialized and configured.

---

# 🚀 06. Understanding the First Launch

When Burp Suite starts for the first time, it asks you to configure the working environment.

This includes selecting the edition, choosing a project type, and selecting a configuration.

## 6.1 Selecting the Edition

Depending on your license status, choose:

- Community Edition.
- Professional Edition.

If you have a valid Professional license, activate it when prompted.

Do not use unofficial license keys or modified builds.

## 6.2 Selecting a Project Type

Burp Suite supports different project storage options.

The most important distinction is between temporary and disk-based projects.

### Temporary Project

A Temporary Project is useful when you want to perform a short testing session without creating a persistent project file.

Characteristics:

- Quick to start.
- Useful for experiments.
- Does not preserve the project's contents after the temporary session ends.
- Suitable for simple demonstrations and short-lived tests.

### New Project on Disk

A disk-based project stores project information in a file on your computer.

This is useful when you want to preserve your testing work.

It can store information such as:

- Proxy history.
- Site map data.
- Project-specific configuration.
- Scan-related information.
- Other project data.

The actual file size depends on the amount of information stored.

### Open Existing Project

This option allows you to reopen an existing disk-based project.

It is useful when continuing a previous penetration testing assessment.

## 6.3 Selecting a Configuration

Burp Suite allows you to use a configuration for your working environment.

A configuration controls settings such as:

- Proxy behavior.
- Tool settings.
- Display preferences.
- Network configuration.
- Other application preferences.

For your first launch, using the default configuration is a sensible choice.

You can customize the configuration later.

## 6.4 Starting Burp Suite

After choosing the required options:

1. Confirm your project selection.
2. Select the default configuration if you are just starting.
3. Click Start Burp.

Burp Suite should now open its main interface.

---

# 🗂️ 07. Understanding Burp Suite Projects

A Burp project represents the working environment for a testing session.

It is useful to think of a project as a container for the information associated with a particular assessment.

For example, when testing an authorized web application, you may want to preserve:

- The captured HTTP traffic.
- The discovered application structure.
- Your scan results.
- Relevant requests.
- Project-specific settings.
- Notes and investigation material.

## 7.1 Temporary vs Disk-Based Projects

| Feature | Temporary Project | Disk-Based Project |
|---|---|---|
| Quick startup | Yes | Yes |
| Persistent project file | No | Yes |
| Preserve project contents after closing | No | Yes |
| Suitable for long assessments | Not recommended | Yes |
| Suitable for short experiments | Yes | Yes |

## 7.2 Choosing the Right Project Type

For learning and experimenting:

A Temporary Project is convenient.

For a serious assessment:

A disk-based project is generally more appropriate because it allows you to preserve your work.

> **Important:** Always distinguish between saving your project and exporting individual results. They are not the same operation.

---

# 🌐 08. Browser Integration

After launching Burp Suite, the next step is to connect a browser to Burp Proxy.

There are two common approaches:

1. Use the embedded Burp browser.
2. Use an external browser such as Google Chrome with a proxy configuration.

Both approaches allow you to inspect HTTP traffic.

## 8.1 Method One — Using Burp's Built-in Browser

Burp Suite includes its own browser, which is preconfigured to work with Burp Proxy.

This is the simplest approach for beginners.

### Steps

1. Open Burp Suite.
2. Navigate to the Proxy tab.
3. Open the Intercept section.
4. Click Open Browser.
5. Wait for the browser to launch.
6. Visit an authorized test website.

All traffic generated by this browser is automatically routed through Burp.

### Advantages

- No external proxy extension is required.
- No manual browser proxy configuration is needed.
- No separate CA certificate installation is needed for its preconfigured browser.
- It provides a quick way to begin manual testing.

### When Should You Use It?

Use the built-in browser when:

- You are learning Burp for the first time.
- You want to test a Web Security Academy lab.
- You want to avoid browser configuration problems.
- You want a dedicated testing environment.

## 8.2 Method Two — Using Google Chrome

You can also use your normal Chrome browser with Burp Suite.

This approach requires configuring the browser to send its traffic through Burp.

For convenient switching, you can use a browser extension such as FoxyProxy.

The basic architecture becomes:

```text
Google Chrome
     |
     v
FoxyProxy
     |
     v
Burp Proxy Listener
     |
     v
Target Website
```

FoxyProxy does not perform the security testing itself.

Its role is to manage browser proxy settings and direct traffic through the configured proxy.

---

# 🧩 09. Configuring FoxyProxy

## 9.1 What Is FoxyProxy?

FoxyProxy is a browser extension that allows you to configure and manage proxy connections.

Instead of manually changing the browser's network configuration every time, you can use FoxyProxy to switch between different proxy profiles.

For Burp Suite, we will create a profile that points to the local Burp Proxy listener.

## 9.2 Installing FoxyProxy

1. Open Google Chrome.
2. Visit the Chrome Web Store.
3. Search for FoxyProxy.
4. Confirm that you are installing the intended FoxyProxy extension.
5. Click Add to Chrome.
6. Confirm the installation.
7. Pin the extension to the browser toolbar if desired.

> **Note:** Extension menus and labels can change between versions. Follow the current interface of the installed FoxyProxy version.

## 9.3 Creating a Burp Proxy Profile

Open the FoxyProxy extension and access its proxy configuration page.

Create a new proxy profile.

Use the following settings:

| Setting | Value |
|---|---|
| Proxy Name | Burp Suite |
| Proxy Type | HTTP |
| Proxy Host | `127.0.0.1` |
| Proxy Port | `8080` |
| Username | Leave empty unless required |
| Password | Leave empty unless required |

### Understanding These Values

**127.0.0.1**

This is the loopback IP address.

It refers to your own computer.

Because Burp Suite is running locally, Chrome sends traffic to your own machine rather than directly to an external proxy server.

**8080**

This is the default local Burp Proxy listener port in a typical configuration.

A listener is the local network endpoint through which Burp accepts incoming browser connections.

**HTTP Proxy Type**

This configures the browser to communicate with the proxy using HTTP proxy semantics.

HTTPS destinations are typically accessed through the HTTP `CONNECT` mechanism.

## 9.4 Saving and Activating the Profile

After entering the configuration:

1. Save the proxy profile.
2. Open the FoxyProxy menu.
3. Select the Burp Suite profile.
4. Confirm that the profile is active.

Your browser should now send its traffic through Burp, provided that the Burp listener is running and correctly configured.

## 9.5 Switching Back to Normal Browsing

When you finish testing, switch FoxyProxy back to its normal browsing mode or disable the Burp proxy profile.

This prevents your everyday browsing traffic from continuing to pass through Burp unintentionally.

---

# 🎧 10. Understanding Burp Proxy Listeners

Before continuing to the CA certificate installation, we need to understand an important concept: the Proxy Listener.

## 10.1 What Is a Proxy Listener?

A Proxy Listener is a network endpoint that accepts incoming connections from browsers or other clients.

In a typical local Burp configuration, the listener is:

```text
127.0.0.1:8080
```

This means:

- `127.0.0.1` is the local host address.
- `8080` is the listening port.

The browser connects to this address, and Burp processes the incoming traffic.

## 10.2 Checking the Listener

In Burp Suite:

1. Open the Proxy tab.
2. Navigate to Proxy settings.
3. Find the Proxy Listeners section.
4. Verify that a listener is configured.
5. Confirm that it is running.

The exact layout may differ slightly between versions.

## 10.3 What If the Listener Is Not Running?

If the listener is missing or disabled, the browser may fail to connect to Burp.

In that case:

1. Open Proxy settings.
2. Inspect the listener configuration.
3. Confirm the local address.
4. Confirm the port.
5. Enable or create the listener if necessary.
6. Save the configuration.

Do not change the host or port in FoxyProxy without ensuring that the listener uses the same values.

---

# 🔐 11. Installing the Burp CA Certificate

This is one of the most important configuration steps when using an external browser.

## 11.1 Why Do We Need the Burp CA Certificate?

HTTPS uses TLS to protect communication between clients and servers.

When you configure Chrome to use Burp Proxy, Burp needs to inspect HTTPS traffic as part of the authorized testing process.

To accomplish this, Burp generates its own Certificate Authority certificate.

The browser must trust this CA certificate so that it accepts the certificates Burp generates for inspected HTTPS hosts.

Without the appropriate trust configuration, Chrome may display errors such as:

```text
Your connection is not private

NET::ERR_CERT_AUTHORITY_INVALID
```

This is the type of error shown in the earlier Chrome screenshot.

It indicates that Chrome does not trust the certificate presented for that connection.

## 11.2 Understanding the Certificate Authority

A Certificate Authority (CA) is an entity that issues and signs digital certificates.

In this testing environment:

- Burp generates a local CA certificate.
- The browser trusts the Burp CA.
- Burp can generate certificates for websites it intercepts.
- The browser can establish its TLS connection through Burp.
- Burp can inspect the HTTP traffic within the proxy.

The Burp CA certificate is generated locally when Burp is first launched and its private key is stored on the computer.

> **Security Warning:** Installing a CA certificate establishes trust in that certificate. Anyone who obtains the corresponding private key may potentially misuse that trust. Never distribute your Burp CA private key, and remove the certificate when you no longer need it.

## 11.3 Step One — Make Sure Burp Is Running

Before downloading the certificate:

1. Launch Burp Suite.
2. Confirm that the Proxy Listener is active.
3. Confirm that FoxyProxy is configured to use the correct listener.
4. Activate the Burp profile in Chrome.

## 11.4 Step Two — Open the Burp Certificate Page

In Chrome, navigate to:

```text
http://burpsuite
```

Alternatively, if this hostname does not resolve in your configuration, use:

```text
http://127.0.0.1:8080
```

You should see the Burp in-browser interface.

This page provides access to the Burp CA certificate.

## 11.5 Step Three — Download the Certificate

On the Burp page:

1. Find the CA Certificate option.
2. Click it.
3. Download the certificate.
4. Remember where Chrome saved the file.

The downloaded certificate is normally in `.der` format.

For example:

```text
cacert.der
```

**Screenshot placeholder:**

```text
![Downloading Burp CA Certificate](images/burp-ca-download.png)
```

## 11.6 Step Four — Open Chrome Certificate Settings

Now we need to install the certificate into the Windows trusted root certificate store.

In Chrome:

1. Click the three-dot menu.
2. Open Settings.
3. Navigate to Privacy and security.
4. Open Security.
5. Select Manage certificates.

Depending on the Chrome and Windows version, the certificate management interface may open through Windows certificate management.

**Screenshot placeholder:**

```text
![Chrome Certificate Settings](images/chrome-certificate-settings.png)
```

## 11.7 Step Five — Import the Certificate

In the certificate management window:

1. Open the Trusted Root Certification Authorities store.
2. Select Import.
3. Start the Certificate Import Wizard.
4. Click Next.
5. Browse to the downloaded Burp certificate.

The certificate is in `.der` format.

If the file does not appear in the selection window, change the file filter to:

```text
All Files (*.*)
```

Select the certificate and continue.

**Screenshot placeholder:**

```text
![Importing the Burp Certificate](images/burp-ca-import.png)
```

## 11.8 Step Six — Select the Certificate Store

When the wizard asks where to place the certificate:

1. Make sure Trusted Root Certification Authorities is selected.
2. Click Next.
3. Review the selected certificate store.
4. Finish the import process.
5. Confirm the Windows security prompt if displayed.

## 11.9 Step Seven — Restart Chrome

After importing the certificate:

1. Close Chrome completely.
2. Make sure all Chrome windows are closed.
3. Open Chrome again.
4. Keep the Burp proxy profile active.

The certificate should now be trusted by the browser through the relevant Windows certificate store.

## 11.10 Why Is This Step Important?

Without the correct certificate trust configuration, Burp may still capture HTTP traffic, but HTTPS connections can fail with certificate warnings.

Once the certificate is trusted correctly, Burp can inspect HTTPS traffic through its proxy without the browser rejecting the locally generated host certificates.

---

# ✅ 12. Verifying the Configuration

After installing the certificate, we need to make sure that everything works correctly.

## 12.1 Test the Proxy Connection

1. Open Burp Suite.
2. Open Proxy.
3. Navigate to Intercept.
4. Make sure interception is disabled for the initial test.
5. Open Chrome.
6. Activate the Burp FoxyProxy profile.
7. Visit a test website that you are authorized to access.

You should be able to see the generated traffic inside Burp.

## 12.2 Test HTTP History

Navigate to:

```text
Proxy → HTTP history
```

You should see HTTP requests and responses generated by your browser.

Typical information includes:

- Host.
- Method.
- URL.
- Status code.
- Response length.
- MIME type.
- Time information.

## 12.3 Test HTTPS

Visit an HTTPS website.

If everything is configured correctly:

- The page should load normally.
- Chrome should not display an untrusted Burp CA warning.
- Burp should record the HTTPS traffic.
- You should be able to inspect the corresponding HTTP messages.

## 12.4 Test Interception

Now enable interception.

Visit an authorized test page.

Burp should pause the outgoing request.

You can inspect it before forwarding it.

Click Forward to allow the request to continue.

Click Drop if you intentionally want to discard the intercepted request.

When you have finished testing, disable interception again to avoid pausing every browser request.

---

# 🧭 13. Understanding the Burp Suite Interface

After starting Burp Suite, you will see the main application interface.

The interface contains a collection of top-level tabs.

These tabs provide access to different tools and features.

The exact arrangement can vary depending on the Burp Suite version, selected features, and customized layout.

In the version shown in our working environment, the interface includes:

| Tab | Primary Purpose |
|---|---|
| Dashboard | Monitor tasks and project activity. |
| Target | Understand the target application and its attack surface. |
| Logger | Record and analyze traffic generated by Burp. |
| Proxy | Intercept and inspect HTTP traffic. |
| Repeater | Manually modify and resend requests. |
| Intruder | Perform customized automated request testing. |
| Collaborator | Investigate out-of-band interactions. |
| Decoder | Encode and decode data. |
| Comparer | Compare two pieces of data. |
| Organizer | Store and annotate interesting messages. |
| Sequencer | Analyze token randomness. |
| Academy | Access Web Security Academy learning content. |
| Discover | Access discovery-related capabilities. |
| Extensions | Extend Burp Suite functionality. |

Some features are only available in Professional Edition.

We will examine the main tools individually.

---

# 🧰 14. Understanding the Main Tools

## 14.1 🏠 Dashboard

The Dashboard is the central monitoring area of Burp Suite.

It provides an overview of automated tasks and project activity.

Instead of opening every individual tool to check what is happening, the tester can use the Dashboard to monitor important operations.

### Main Purpose

The Dashboard helps you:

- Monitor automated tasks.
- Review scan activity.
- Monitor live tasks.
- Inspect task status.
- Review important project activity.
- Access task-related information.

### Understanding Its Role

Consider a testing session where you are running a scan against an authorized application.

You may want to know:

- Is the scan running?
- Has it finished?
- Are there discovered issues?
- Did the task encounter an error?
- What is the current task status?

The Dashboard provides a central location for monitoring this type of activity.

### Community vs Professional

The Dashboard is available across the desktop editions, but some of the automated tasks it monitors, particularly Professional scanning tasks, are only available in Professional Edition.

---

## 14.2 🎯 Target

The Target tool helps you understand the application you are testing.

It provides information about discovered hosts, paths, and application resources.

One of its most important components is the Site map.

### What Is the Site Map?

A Site map is a structured representation of the application's discovered resources.

It can contain:

- Domains.
- Subdomains.
- Directories.
- Web pages.
- API endpoints.
- Parameters.
- Other discovered resources.

As you browse the application through Burp, the Site map can grow as new resources are discovered.

### Example

Imagine that you are testing:

```text
https://example.com
```

During browsing, you visit:

```text
/login
/register
/profile
/api/users
/api/orders
/admin
```

These resources may appear in the Site map.

This helps you build an overview of the application's structure.

### Why Is the Target Tool Important?

It helps answer questions such as:

- Which endpoints have been discovered?
- Which parts of the application have been visited?
- Are there interesting directories?
- Are there API endpoints?
- Which resources deserve further investigation?

### Understanding Scope

Scope is an important concept in penetration testing.

It defines which hosts and resources are included in your intended testing target.

For example, a program may authorize testing of:

```text
app.example.com
api.example.com
```

But exclude:

```text
payments.example.com
```

The tester should configure and respect the authorized scope.

This helps avoid accidentally testing unrelated systems.

### Community vs Professional

The Target tool and core Site map functionality are available in both editions.

Some advanced automated discovery and scanning workflows are Professional-only.

---

## 14.3 🌐 Proxy

Proxy is one of the most important tools in Burp Suite.

It acts as an intermediary between the browser and the target application.

Its primary purpose is to capture, inspect, and modify HTTP traffic.

### Main Proxy Components

#### A. Intercept

The Intercept section allows the tester to pause requests and responses.

When interception is enabled, Burp can stop a request before it reaches the target.

The tester can then inspect or modify it.

Important actions include:

| Action | Meaning |
|---|---|
| Forward | Send the intercepted message onward. |
| Drop | Discard the intercepted message. |
| Intercept is on | Enable interception. |
| Intercept is off | Allow traffic to pass without pausing every message. |

#### B. HTTP History

HTTP History stores a record of HTTP requests and responses that pass through Burp Proxy.

This is extremely useful because not every request needs to be intercepted manually.

Even when interception is disabled, the tester can review captured traffic later.

For example:

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer <TOKEN>
Accept: application/json
```

The tester can inspect this request to understand:

- The endpoint.
- The HTTP method.
- The authentication mechanism.
- The headers.
- The request parameters.

#### C. WebSockets History

WebSockets provide a persistent communication channel between a client and server.

Unlike ordinary HTTP request-response exchanges, WebSocket connections can support messages flowing in both directions over an established connection.

Burp provides WebSockets History to help inspect these communications.

This is useful when testing applications that use:

- Real-time messaging.
- Live notifications.
- Chat functionality.
- Real-time dashboards.
- Other WebSocket-based features.

#### D. Proxy Settings

The Proxy settings section controls how Burp Proxy operates.

It includes configuration related to:

- Proxy listeners.
- Request interception.
- Response interception.
- TLS certificates.
- Connection handling.
- Other proxy-related behavior.

#### E. Match and Replace

Match and Replace rules allow you to modify selected parts of HTTP messages automatically.

For example, a rule might replace a specific header value before a request is forwarded.

This can help when testing applications that require particular headers or request characteristics.

### Community vs Professional

Proxy's essential manual interception and traffic inspection capabilities are available in both Community and Professional editions.

---

## 14.4 📋 Logger

Logger is a tool for recording and analyzing HTTP traffic generated by Burp Suite.

It is particularly useful when you want to understand the activity generated by Burp itself.

For example, Burp may generate traffic through:

- Its tools.
- Automated tasks.
- Extensions.
- Other internal operations.

Logger helps record and inspect this activity.

### Why Is Logger Useful?

It provides additional visibility into the requests generated during a testing session.

It can help you:

- Investigate unexpected traffic.
- Understand what an extension is doing.
- Review generated HTTP requests.
- Analyze Burp activity.

### Community vs Professional

Logger is available in both desktop editions.

---

## 14.5 🔁 Repeater

Repeater is one of the most important tools for manual penetration testing.

Its main purpose is to allow the tester to modify an HTTP request and send it again.

This is useful when investigating how an application responds to different inputs.

### How Does Repeater Work?

Suppose you capture the following request:

```http
GET /api/users/1001 HTTP/1.1
Host: example.com
Authorization: Bearer <TOKEN>
Accept: application/json
```

You can send this request to Repeater.

Inside Repeater, you can:

1. Inspect the request.
2. Modify the request path.
3. Change parameters.
4. Modify headers.
5. Change the request body when applicable.
6. Send the request.
7. Inspect the server response.
8. Compare the results of different requests.

### Example: Investigating an Object Identifier

Suppose an authorized test application uses:

```http
GET /api/users/1001
```

You want to understand how the application handles a different object identifier.

You can modify the path in Repeater:

```http
GET /api/users/1002
```

Then send the request and inspect the response.

The purpose is to investigate whether the application's authorization controls are correctly enforced.

A different response does not automatically prove a vulnerability. You must determine whether the application has improperly disclosed or exposed another user's data.

### Why Is Repeater So Important?

Repeater supports controlled, repeatable manual testing.

It is especially useful for:

- Authentication testing.
- Authorization testing.
- Parameter manipulation.
- API testing.
- Input validation.
- Business logic investigation.
- Response comparison.

### Community vs Professional

Repeater is available in both Community and Professional editions.

It is one of the most important tools to master even if you only use the free edition.

---

## 14.6 ⚡ Intruder

Intruder is designed for customized automated request testing.

It allows the tester to define positions within a request and supply different values for those positions.

Burp then sends requests using the configured payloads.

### Why Is Intruder Useful?

Manually repeating the same request with many different values can become time-consuming.

Intruder helps automate this process.

It can be useful for:

- Parameter testing.
- Identifier enumeration in authorized environments.
- Input fuzzing.
- Testing validation behavior.
- Repeating requests with controlled payloads.

### Understanding Intruder's Main Components

#### A. Target

The Target section defines the destination of the requests.

It includes information such as the host, port, and protocol.

#### B. Positions

Positions define which parts of the request will be replaced with payload values.

For example:

```http
GET /api/users/§1001§ HTTP/1.1
Host: example.com
```

The `§` markers identify the selected payload position.

#### C. Payloads

Payloads are the values that Intruder inserts into the selected positions.

They can be supplied from different sources, depending on the configured payload type.

#### D. Payload Processing

Payload processing allows you to transform payload values before they are inserted into requests.

For example, you may need to encode or otherwise modify a value to test how an application processes it.

#### E. Attack Types

Intruder supports different attack types.

| Attack Type | Purpose |
|---|---|
| Sniper | Tests payload positions individually using one payload set. |
| Battering ram | Inserts the same payload value into all selected positions. |
| Pitchfork | Uses multiple payload sets in parallel, pairing their values by position. |
| Cluster bomb | Uses combinations of values from multiple payload sets. |

These attack types are useful for different testing scenarios.

### Community vs Professional

Intruder exists in both editions.

However, Community Edition has significantly restricted attack speed compared with Professional Edition.

Professional Edition provides more efficient Intruder workflows and additional capabilities.

> **Important:** Intruder should be used carefully. Automated requests can affect application availability and generate significant traffic. Use it only within an authorized scope and at an appropriate rate.

---

## 14.7 🌍 Collaborator — Professional Only

Burp Collaborator is a tool designed to help identify out-of-band vulnerabilities.

These are vulnerabilities where the impact may not be visible directly in the immediate HTTP response.

Instead, the application may trigger an interaction with an external system.

### Understanding Out-of-Band Interactions

Imagine that an application receives input and processes it on the server.

The server may then initiate an external network interaction as part of that processing.

The tester may not see an obvious indication in the browser response.

Collaborator helps detect such interactions through a unique external interaction address.

### Why Is Collaborator Useful?

It can support investigations involving:

- Blind SSRF.
- Blind XXE.
- Certain blind injection scenarios.
- Other out-of-band interaction vulnerabilities.

### Basic Concept

1. Generate a unique Collaborator interaction address.
2. Use it in an authorized test case.
3. Trigger the application behavior.
4. Monitor whether an interaction occurs.
5. Analyze the interaction details.
6. Validate the potential vulnerability.

### Community vs Professional

**Professional Edition only.**

---

## 14.8 🔄 Decoder

Decoder is used to encode and decode data.

Web applications frequently use different data representations.

A tester may encounter:

- URL-encoded values.
- Base64 strings.
- HTML entities.
- Hexadecimal representations.
- Other encoded data.

Decoder helps transform these representations into a more understandable format.

### Example: URL Encoding

Original value:

```text
hello world
```

URL-encoded representation:

```text
hello%20world
```

Decoder can help transform the encoded value back into its original representation.

### Example: Base64

Original text:

```text
admin
```

Base64 representation:

```text
YWRtaW4=
```

Decoder can decode the Base64 value.

### Why Is Decoder Useful?

It helps when inspecting:

- Encoded parameters.
- Cookies.
- Tokens.
- Request bodies.
- API data.
- Application-generated values.

### Community vs Professional

Decoder is available in both editions.

---

## 14.9 🔍 Comparer

Comparer is used to identify differences between two pieces of data.

It is particularly useful when two HTTP responses look similar but may contain important differences.

### Example

Suppose you send two requests:

```http
GET /api/profile HTTP/1.1
```

And:

```http
GET /api/profile?view=public HTTP/1.1
```

You receive two responses.

Instead of manually inspecting every character, you can send the responses to Comparer.

Comparer helps highlight the differences.

### Why Is Comparer Useful?

It can help identify:

- Changes in response content.
- Differences between users' responses.
- Differences between authentication states.
- Changes caused by modified parameters.
- Differences between application behavior before and after a test.

### Community vs Professional

Comparer is available in both editions.

---

## 14.10 🎲 Sequencer

Sequencer is used to analyze the randomness of application-generated tokens.

Some applications rely on unpredictable values for security-sensitive purposes.

Examples include:

- Session identifiers.
- Authentication-related tokens.
- Other security-sensitive random values.

If these values are predictable, an attacker may be able to exploit weaknesses in the application's security design.

### What Does Sequencer Do?

Sequencer collects samples of tokens and analyzes their statistical properties.

It helps evaluate whether the generated values appear sufficiently random.

### Basic Workflow

1. Identify the token you want to analyze.
2. Capture a sample of generated values.
3. Send the samples to Sequencer.
4. Configure the analysis.
5. Run the statistical tests.
6. Review the results.

### Important Note

Statistical randomness analysis does not automatically prove that a token is secure or insecure.

The tester must understand the token generation mechanism and interpret the results appropriately.

### Community vs Professional

Sequencer is available in both desktop editions.

---

## 14.11 📂 Organizer

Organizer provides a place to store and annotate HTTP messages that you want to investigate later.

During a long testing session, you may capture many interesting requests and responses.

Keeping track of all of them can become difficult.

Organizer helps preserve selected messages in a more organized way.

### Why Is Organizer Useful?

It can help you:

- Save interesting HTTP messages.
- Group related investigation material.
- Add annotations.
- Organize testing evidence.
- Return to important requests later.

### Example

During an API security assessment, you may find several interesting requests:

```text
GET /api/users/me
GET /api/orders
POST /api/profile/update
DELETE /api/address/12
```

You can organize the relevant messages so that you can revisit them during your investigation.

### Community vs Professional

Organizer is included in the desktop toolset.

---

## 14.12 🔬 Scanner — Professional Only

Burp Scanner is an automated web vulnerability scanner included in Burp Suite Professional.

It helps identify potential security vulnerabilities by crawling and auditing web applications.

### What Is Crawling?

Crawling is the process of discovering application content and functionality.

For example, the scanner may discover:

- Pages.
- Links.
- Forms.
- Parameters.
- Application paths.
- Other accessible resources.

### What Is Auditing?

Auditing involves testing discovered functionality for potential security vulnerabilities.

The scanner uses different testing techniques to investigate the application.

### Two Important Activities

**Crawl:** Discover the application's structure and content.

**Audit:** Test the discovered application functionality for security issues.

These activities work together to support automated vulnerability assessment.

### Scanner Workflow

1. Define the authorized target.
2. Configure the scan scope.
3. Configure authentication if required.
4. Select the scan configuration.
5. Start the scan.
6. Monitor its progress.
7. Review identified issues.
8. Validate the findings manually.
9. Generate a report if needed.

### Why Is Manual Validation Important?

Automated scanners may produce false positives or findings that require additional investigation.

A scanner finding is not automatically a confirmed vulnerability.

The tester must examine the evidence, understand the application behavior, and validate the security impact.

### Community vs Professional

**Burp Scanner is a Professional Edition feature.**

Community Edition does not provide the same automated vulnerability scanning capability.

---

## 14.13 🧩 Extensions

Extensions allow you to expand and customize Burp Suite.

The built-in tools cover many common testing requirements, but additional capabilities may be useful for specialized tasks.

Extensions can add new functionality, integrate other tools, and improve existing workflows.

### What Can Extensions Do?

Depending on the extension, they may help with:

- Request analysis.
- Parameter discovery.
- API testing.
- Data transformation.
- Custom automation.
- Additional vulnerability checks.
- Specialized testing workflows.

### BApp Store

The BApp Store is the official extension marketplace associated with Burp Suite.

It allows users to discover and install supported extensions.

### Installing an Extension

A typical installation workflow is:

1. Open the Extensions tab.
2. Navigate to the BApp Store.
3. Search for the required extension.
4. Review its description and requirements.
5. Install the extension.
6. Verify that it loaded successfully.

Some extensions require additional runtimes or dependencies.

Always review an extension's requirements before installing it.

### Community vs Professional

Extensions are supported across the desktop editions, but individual extensions may have their own compatibility or licensing requirements.

---

## 14.14 🧰 Additional Tools

Burp Suite includes several additional tools and features that complement the main testing workflow.

### A. Burp's Browser

A Chromium-based browser integrated with Burp Suite.

It is preconfigured to work with the proxy and is useful for starting manual testing without external browser configuration.

### B. Inspector

Inspector provides additional ways to examine and edit HTTP and WebSocket messages.

It helps display structured information from selected message components.

### C. DOM Invader

DOM Invader helps investigate client-side security issues, including DOM-based Cross-Site Scripting.

It can also support testing involving web messages and prototype pollution.

### D. Clickbandit

Clickbandit helps generate clickjacking proof-of-concept demonstrations.

### E. Engagement Tools

Professional Edition includes additional engagement-related functionality, such as target analysis and content discovery tools.

### F. Academy

The Academy tab provides access to Web Security Academy learning content from within Burp Suite.

It is particularly useful for connecting practical testing with structured security training.

### G. Discover

Discover provides access to discovery-related capabilities available in the current application version.

### H. Command Palette

The Command Palette provides a quick way to find and execute available commands.

### I. Search

Search helps locate relevant information within Burp Suite.

### J. Settings

Settings control how Burp Suite behaves.

They include application, project, tool, network, session, and user-interface configurations.

---

# 📡 15. Understanding HTTP Requests and Responses

To use Burp Suite effectively, you must understand the structure of HTTP communication.

Burp Suite gives you direct access to HTTP messages, but understanding those messages is essential for interpreting application behavior.

## 15.1 What Is an HTTP Request?

An HTTP request is a message sent by a client to a server.

It contains information describing the requested operation.

Example:

```http
GET /api/users/1001 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer <TOKEN>
```

Let's examine each component.

### Request Method

```http
GET
```

The HTTP method indicates the type of operation requested.

Common methods include:

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource. |
| POST | Submit data or initiate an operation. |
| PUT | Replace a resource representation. |
| PATCH | Partially update a resource. |
| DELETE | Request deletion of a resource. |
| HEAD | Retrieve response headers without the response body. |
| OPTIONS | Discover communication options supported by a resource. |

The actual behavior depends on how the application implements each endpoint.

### Request Path

```text
/api/users/1001
```

This identifies the requested resource.

### HTTP Version

```http
HTTP/1.1
```

This identifies the HTTP protocol version used by the message.

### Host Header

```http
Host: example.com
```

This identifies the destination hostname.

### User-Agent

```http
User-Agent: Mozilla/5.0
```

This describes the client software making the request.

### Accept Header

```http
Accept: application/json
```

This indicates the response media types that the client can accept.

### Authorization Header

```http
Authorization: Bearer <TOKEN>
```

This carries authentication information.

Bearer tokens are commonly used in API authentication mechanisms.

## 15.2 What Is an HTTP Response?

An HTTP response is the message returned by the server after processing a request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 45

{
  "id": 1001,
  "username": "testuser"
}
```

### Status Line

```http
HTTP/1.1 200 OK
```

It contains:

- The HTTP version.
- The status code.
- The reason phrase.

### Content-Type

```http
Content-Type: application/json
```

This indicates the media type of the response body.

### Response Body

```json
{
  "id": 1001,
  "username": "testuser"
}
```

This contains the actual response data.

## 15.3 Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

These codes provide useful information, but they should not be interpreted in isolation.

For example, a `403 Forbidden` response does not always mean that the application has correctly enforced authorization. You must investigate the full behavior and context.

---

# 🔄 16. Understanding the Main Burp Suite Workflow

Now that we understand the tools, let's connect them into one practical workflow.

Imagine that you are performing an authorized security assessment of a web application.

The following workflow demonstrates how the main tools can work together.

## Step 1 — Define the Target

Start by identifying the application and defining the authorized testing scope.

Use Target to understand the application structure.

Your objective is to know which hosts and resources are included in the assessment.

## Step 2 — Browse the Application

Open the application through Burp's browser or your configured external browser.

Navigate through the application's normal functionality.

Examples include:

- Login.
- Registration.
- Profile management.
- Search.
- Account settings.
- API-backed functionality.

## Step 3 — Capture Traffic

Open Proxy and review HTTP History.

Identify requests that are relevant to your investigation.

For example:

```http
GET /api/profile
```

or:

```http
POST /api/profile/update
```

## Step 4 — Inspect the Request

Examine:

- HTTP method.
- URL path.
- Headers.
- Cookies.
- Authentication tokens.
- Parameters.
- Request body.

Understand how the application processes the request.

## Step 5 — Send the Request to Repeater

Select an interesting request and send it to Repeater.

This gives you a separate environment for manual investigation.

## Step 6 — Modify and Resend

Make controlled changes to the request.

Depending on the test objective, you may investigate:

- Parameter validation.
- Authentication behavior.
- Authorization enforcement.
- HTTP method handling.
- Application responses.

Send the modified request and inspect the result.

## Step 7 — Use Additional Tools

Depending on the information you discover, you may use:

| Tool | Example Use |
|---|---|
| Decoder | Understand encoded values. |
| Comparer | Compare two HTTP responses. |
| Intruder | Test multiple controlled input values. |
| Sequencer | Analyze token randomness. |
| Collaborator | Investigate out-of-band behavior. |
| Logger | Review Burp-generated traffic. |
| Organizer | Save important requests. |
| Scanner | Automate vulnerability testing in Professional Edition. |

## Step 8 — Validate Your Findings

Do not rely on a single response or automated result.

Investigate the behavior, repeat the test when appropriate, and determine whether the issue represents a real security vulnerability.

## Step 9 — Document the Results

Preserve relevant evidence.

A good security finding should explain:

- What was tested.
- What behavior was observed.
- What the security issue is.
- How it can be reproduced safely.
- What impact it has.
- What evidence supports the conclusion.

---

# 🆚 17. Burp Suite Community vs Professional

Understanding the differences between the editions is important when selecting the right version.

Both editions provide essential functionality, but Professional includes additional capabilities intended for more advanced and efficient testing.

## 17.1 Main Differences

| Feature | Community | Professional |
|---|:---:|:---:|
| Proxy | ✅ | ✅ |
| HTTP History | ✅ | ✅ |
| Target / Site Map | ✅ | ✅ |
| Repeater | ✅ | ✅ |
| Intruder | ⚠️ Restricted speed | ✅ |
| Decoder | ✅ | ✅ |
| Comparer | ✅ | ✅ |
| Sequencer | ✅ | ✅ |
| Logger | ✅ | ✅ |
| Organizer | ✅ | ✅ |
| Extensions | ✅ | ✅ |
| Burp's Browser | ✅ | ✅ |
| DOM Invader | ✅ | ✅ |
| Burp Scanner | ❌ | ✅ |
| Automated Crawl and Audit | ❌ | ✅ |
| Burp Collaborator | ❌ | ✅ |
| Professional Scan Reporting | ❌ | ✅ |
| Advanced Automated Workflows | Limited | Expanded |

*Feature availability should always be checked against the current official edition documentation and release.*

## 17.2 Community Edition

Community Edition is a useful starting point for learning.

It provides the core manual testing capabilities needed to understand how web applications communicate.

A beginner can learn:

- HTTP fundamentals.
- Proxy interception.
- Request manipulation.
- Response analysis.
- Manual vulnerability testing.
- API request investigation.
- Data encoding and decoding.

The biggest limitation is that some advanced automation features are not available.

## 17.3 Professional Edition

Professional Edition is designed for more efficient security testing.

It provides additional capabilities that can help testers work with larger applications and more complex assessments.

Important advantages include:

- Automated vulnerability scanning.
- Advanced crawling.
- More efficient Intruder operations.
- Collaborator.
- Scan management.
- Reporting.
- Additional automation and workflow functionality.

## 17.4 Which Edition Is More Suitable?

For someone learning Web and API Penetration Testing, Community Edition is a valuable starting point.

However, Professional Edition becomes particularly useful when you need:

- Automated crawling and scanning.
- More efficient Intruder testing.
- Collaborator-based investigations.
- Advanced assessment workflows.
- Professional scan reporting.

The choice depends on your testing requirements, available budget, and licensing.

---

# ⚙️ 18. Essential Configuration and Settings

Burp Suite includes many configuration options.

You do not need to understand every setting immediately, but you should become familiar with the most important categories.

## 18.1 Proxy Settings

Control how Burp accepts and processes browser traffic.

Important areas include:

- Proxy listeners.
- Interception rules.
- TLS certificates.
- Request handling.
- Response handling.

## 18.2 Project Settings

Project settings control configuration associated with a particular project.

Examples include:

- Scope.
- Collaborator configuration.
- Task settings.
- Logging.
- Project-specific behavior.

## 18.3 Network Settings

These settings control network communication behavior.

They include:

- Connections.
- DNS.
- TLS.
- HTTP.

They are particularly relevant when troubleshooting connectivity and protocol-related issues.

## 18.4 Session Settings

Session settings help manage application sessions and authentication-related behavior.

They include:

- Session handling rules.
- Session handling actions.
- Macros.
- Other session-related configuration.

## 18.5 User Interface Settings

These control how Burp Suite looks and behaves.

Examples include:

- Side panels.
- Message editor.
- Hotkeys.
- Display preferences.
- Layout customization.

## 18.6 Extensions Settings

These settings control extension-related functionality.

They can help you manage installed extensions and their configuration.

---

# 🛠️ 19. Common Problems and Troubleshooting

Even after correctly installing Burp Suite, you may encounter configuration or connectivity problems.

The following section explains some common situations.

## 19.1 Chrome Displays NET::ERR_CERT_AUTHORITY_INVALID

### Possible Cause

Chrome does not trust the certificate presented by Burp.

### Solution

1. Confirm Burp is running.
2. Confirm the browser is connected to the correct listener.
3. Download the current Burp CA certificate.
4. Import it into the appropriate Trusted Root Certification Authorities store.
5. Restart Chrome.
6. Test an HTTPS website again.

If you previously installed a different Burp CA certificate, make sure you are using the correct certificate for the current installation.

## 19.2 Chrome Cannot Connect to the Website

### Possible Causes

- Burp is not running.
- The listener is disabled.
- FoxyProxy is using the wrong host.
- The configured port does not match.
- The browser is using a different proxy profile.

### Solution

Check:

```text
Proxy Host: 127.0.0.1
Proxy Port: 8080
```

Then verify that Burp has a running listener using the same address and port.

## 19.3 No Requests Appear in HTTP History

### Possible Causes

- FoxyProxy is not active.
- The browser is bypassing Burp.
- The listener is not running.
- You are inspecting a different Burp project or session.
- The traffic is being generated by a different application.

### Solution

1. Activate the correct FoxyProxy profile.
2. Confirm the listener is active.
3. Open a new browser tab.
4. Visit a test website.
5. Review Proxy → HTTP history.

## 19.4 Browser Requests Keep Pausing

### Cause

Interception is enabled.

### Solution

Go to:

```text
Proxy → Intercept
```

Switch:

```text
Intercept is on
```

to:

```text
Intercept is off
```

Traffic can then pass through without pausing for every intercepted message.

## 19.5 HTTPS Works in Burp's Browser but Not in Chrome

### Possible Cause

Burp's embedded browser is already configured to trust Burp, while Chrome requires its own appropriate trust configuration.

### Solution

Check the Chrome proxy configuration and install the Burp CA certificate in the correct certificate store.

## 19.6 Burp Suite Is Running Slowly

### Possible Causes

- Insufficient RAM.
- Large project files.
- Multiple active automated tasks.
- Too many stored messages.
- Intensive scans.
- Many open Repeater tabs.

### Solution

- Close unnecessary tools and tabs.
- Reduce the number of concurrent tasks.
- Review project size.
- Allocate appropriate system resources.
- Use a suitable project configuration.

---

# 🔒 20. Security Considerations and Best Practices

Burp Suite is a powerful security testing platform, and its capabilities must be used responsibly.

## 20.1 Always Respect Testing Authorization

Only test applications and systems for which you have explicit authorization.

For bug bounty programs, carefully read the program's scope and rules.

Do not assume that every subdomain or related service is included in the authorized scope.

## 20.2 Configure Scope Before Testing

Use the Target tool to define the authorized testing scope.

This helps reduce accidental interactions with unrelated systems.

## 20.3 Be Careful With Automated Testing

Automated tools can generate significant traffic.

Intruder and Scanner should be configured carefully to avoid disrupting applications.

## 20.4 Protect Sensitive Information

Burp projects may contain sensitive information such as:

- Authentication cookies.
- Session tokens.
- Personal data.
- API keys.
- Request bodies.
- Other application information.

Do not upload raw project files to public repositories unless they have been reviewed and sanitized.

## 20.5 Protect the Burp CA Private Key

The Burp CA private key is sensitive.

Do not distribute it or share it with other people.

Only install the CA certificate in environments where you understand and accept the trust implications.

## 20.6 Validate Automated Findings

Automated results should be treated as potential findings until validated.

A professional tester must understand the underlying behavior and demonstrate the security impact.

---

# 🎯 21. Final Overview

Burp Suite is much more than an HTTP proxy.

It is an integrated security testing platform that combines manual inspection, request manipulation, automation, traffic analysis, and additional testing capabilities.

Understanding how the tools work together is more important than simply memorizing their names.

A good starting point is to master the following tools:

1. **Proxy** — Understand and inspect application traffic.
2. **Target** — Map the application's structure.
3. **Repeater** — Perform controlled manual request testing.
4. **Intruder** — Automate customized request testing.
5. **Decoder** — Understand encoded data.
6. **Comparer** — Identify differences between responses.
7. **Sequencer** — Investigate token randomness.
8. **Scanner** — Understand automated vulnerability assessment in Professional Edition.
9. **Collaborator** — Investigate out-of-band vulnerabilities in Professional Edition.

As you progress, you will develop the ability to use these tools together as part of a structured Web and API penetration testing methodology.

> **Final Learning Principle:** Do not focus only on learning where each button is located. Focus on understanding what information the tool provides, why you need that information, how to interpret it, and how it contributes to identifying and validating security vulnerabilities.

---

**End of Document**

*Burp Suite — Installation, Configuration & Usage Guide*  
*Web Application Security & API Penetration Testing Learning Portfolio*
