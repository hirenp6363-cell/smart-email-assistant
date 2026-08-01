# ✉️ Smart Email Writer

Smart Email Writer is an **AI-powered Gmail reply assistant** built using **Java, Spring Boot, Google Gemini API, and a Chrome Extension**.

The extension integrates directly into Gmail, analyzes the content of an email, sends the context to a Spring Boot backend, generates a relevant response using Google's Gemini API, and automatically inserts the generated reply into Gmail's reply composer.

The project demonstrates the integration of **Generative AI with a real-world browser workflow** using REST APIs and a Spring Boot backend.

---

## 📸 Demo

### 1. AI Reply Integration with Gmail

The Chrome extension integrates directly with Gmail's reply composer and adds a custom **AI-Reply** button alongside Gmail's native controls.

![AI Reply Integration](screenshots/ai-reply-integration.png)

---

### 2. Email Before Generating a Reply

When an email is opened, the user can click **Reply** and then select **AI-Reply**.

The extension extracts the relevant email content and sends it to the Spring Boot backend.

![Email Before AI Reply](screenshots/email-before-ai-reply.png)

---

### 3. AI-Generated Email Reply

The Spring Boot backend processes the request and communicates with the **Google Gemini API**.

The generated response is returned to the Chrome extension and automatically inserted into Gmail's reply composer.

The user can review, modify, and send the generated response.

![AI Generated Reply](screenshots/ai-generated-reply.png)

---

## 🚀 Features

* 🤖 **AI-Powered Email Replies** — Generates context-aware email responses using Google Gemini.
* 📧 **Gmail Integration** — Works directly inside Gmail through a Chrome extension.
* 🧩 **Custom AI-Reply Button** — Adds an AI reply option to Gmail's reply composer.
* 📝 **Email Context Extraction** — Extracts the content of the received email before generating a response.
* 🎭 **Custom Reply Tone Support** — Allows the AI response to be generated according to the requested tone.
* ⚡ **Spring Boot REST API** — Handles communication between the browser extension and Gemini.
* 🔄 **Automatic Reply Injection** — Inserts the generated response directly into Gmail's compose area.
* 🔐 **Environment-Based API Configuration** — Gemini credentials can be kept outside the source code using environment variables.
* ✏️ **Editable AI Responses** — Users can review and modify generated replies before sending them.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring Web
* Maven
* REST APIs
* WebClient

### AI Integration

* Google Gemini API

### Chrome Extension

* JavaScript
* HTML
* CSS
* Chrome Extension APIs
* DOM Manipulation
* Gmail UI Integration

### Development Tools

* IntelliJ IDEA
* Visual Studio Code
* Postman
* Git
* GitHub

---

## 🏗️ System Architecture

```text
┌──────────────────────────────┐
│            Gmail             │
│                              │
│   User opens an email and    │
│        clicks Reply          │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Chrome Extension       │
│                              │
│  • Detects Gmail composer    │
│  • Adds AI-Reply button      │
│  • Extracts email content    │
└──────────────┬───────────────┘
               │
               │ HTTP Request
               ▼
┌──────────────────────────────┐
│     Spring Boot Backend      │
│                              │
│  • REST Controller           │
│  • Email Generator Service   │
│  • Prompt Construction       │
└──────────────┬───────────────┘
               │
               │ API Request
               ▼
┌──────────────────────────────┐
│      Google Gemini API       │
│                              │
│   Generates context-aware    │
│        email response        │
└──────────────┬───────────────┘
               │
               │ Generated Response
               ▼
┌──────────────────────────────┐
│       Chrome Extension       │
│                              │
│  Inserts generated response  │
│  into Gmail reply composer   │
└──────────────────────────────┘
```

---

## ⚙️ How It Works

### 1. Gmail Integration

The Chrome extension runs within Gmail and observes the Gmail interface.

When the user opens the reply composer, the extension injects an **AI-Reply** button into the Gmail UI.

### 2. Email Content Extraction

When the user clicks **AI-Reply**, the extension identifies and extracts the content of the email being replied to.

### 3. Request to Spring Boot

The extension sends the extracted email content to the Spring Boot REST API.

A request can conceptually contain information such as:

```json
{
  "emailContent": "Hi, can we schedule a meeting tomorrow to discuss the project?",
  "tone": "professional"
}
```

### 4. Prompt Construction

The Spring Boot service uses the received email content to construct an appropriate prompt for Gemini.

For example:

```text
Generate a professional email reply for the following email:

Hi, can we schedule a meeting tomorrow to discuss the project?
```

### 5. Gemini API Request

The Spring Boot backend sends the generated prompt to the **Google Gemini API**.

Gemini analyzes the context and generates an appropriate email response.

### 6. Response Processing

The backend processes Gemini's API response and extracts the generated text.

The generated reply is then returned to the Chrome extension.

### 7. Gmail Reply Injection

The extension receives the generated response and inserts it directly into Gmail's reply composer.

The user remains in control and can edit the response before sending it.

---

## 🔄 Application Flow

```text
Incoming Email
      │
      ▼
Open Email in Gmail
      │
      ▼
Click Reply
      │
      ▼
AI-Reply Button Appears
      │
      ▼
Click AI-Reply
      │
      ▼
Extract Email Content
      │
      ▼
Send HTTP Request
      │
      ▼
Spring Boot REST API
      │
      ▼
Construct Gemini Prompt
      │
      ▼
Google Gemini API
      │
      ▼
Generate Context-Aware Reply
      │
      ▼
Spring Boot Processes Response
      │
      ▼
Return Reply to Chrome Extension
      │
      ▼
Insert Reply into Gmail
      │
      ▼
User Reviews / Edits
      │
      ▼
Send Email
```

---

## 📁 Project Structure

The application consists of two primary components:

1. **Spring Boot Backend**
2. **Chrome Extension**

Example project structure:

```text
Smart-Email-Writer/
│
├── smart-email-assistant/
│   │
│   ├── src/
│   │   ├── main/
│   │   │   │
│   │   │   ├── java/
│   │   │   │   └── com/
│   │   │   │       └── SnapCode/
│   │   │   │           └── smart_email_assistant/
│   │   │   │               │
│   │   │   │               ├── EmailWriterSbApplication.java
│   │   │   │               │
│   │   │   │               └── app/
│   │   │   │                   ├── EmailGeneratorController.java
│   │   │   │                   ├── EmailGeneratorService.java
│   │   │   │                   └── EmailRequest.java
│   │   │   │
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   │
│   │   └── test/
│   │
│   └── pom.xml
│
├── chrome-extension/
│   ├── manifest.json
│   ├── content.js
│   ├── content.css
│   └── icons/
│
├── screenshots/
│   ├── ai-reply-integration.png
│   ├── email-before-ai-reply.png
│   └── ai-generated-reply.png
│
└── README.md
```

> The exact folder names may vary depending on the current repository structure.

---

## 🔌 REST API

The Chrome extension communicates with the Spring Boot backend using HTTP.

### Generate Email Reply

```http
POST /api/email/generate
```

Example request:

```json
{
  "emailContent": "Thank you for applying. Are you available for an interview tomorrow?",
  "tone": "professional"
}
```

Example generated response:

```text
Thank you for reaching out. I appreciate the opportunity to interview.

I would be available tomorrow and would be happy to discuss the position further.

Best regards
```

> Refer to `EmailGeneratorController.java` for the exact endpoint and request mapping used by the current implementation.

---

## 🔑 Configuration

The backend requires access to the Google Gemini API.

The application can use environment variables to keep API configuration outside the source code.

### `application.properties`

```properties
gemini.api.url=${GEMINI_URL}
gemini.api.key=${GEMINI_API_KEY}
```

### Required Environment Variables

| Environment Variable | Description                                  |
| -------------------- | -------------------------------------------- |
| `GEMINI_URL`         | Google Gemini API endpoint                   |
| `GEMINI_API_KEY`     | API key used to authenticate Gemini requests |

---

## 🔐 API Key Security

**Never commit your real Gemini API key to GitHub.**

Do not store credentials directly in committed source files:

```properties
gemini.api.key=YOUR_REAL_API_KEY
```

Instead, use environment variables:

```properties
gemini.api.key=${GEMINI_API_KEY}
```

If an API key has previously been committed to a public Git repository, simply deleting it from the latest commit is not sufficient because it may still exist in Git history.

In that situation, revoke the exposed key and generate a new one.

---

# 💻 Running the Project Locally

## Prerequisites

Make sure the following are installed:

* Java 21 or later
* Maven
* Google Chrome
* Git
* IntelliJ IDEA or another Java IDE
* Valid Google Gemini API credentials

---

## 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the backend:

```bash
cd smart-email-assistant
```

---

## 2. Configure Gemini API

### Windows PowerShell

Set the required environment variables:

```powershell
$env:GEMINI_URL="YOUR_GEMINI_API_URL"
$env:GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

These variables are available to applications launched from the same PowerShell session.

---

### IntelliJ IDEA

If you're running the application through IntelliJ IDEA:

Go to:

```text
Run
→ Edit Configurations
→ EmailWriterSbApplication
→ Environment Variables
```

Add:

```text
GEMINI_URL=YOUR_GEMINI_API_URL
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
```

Apply the changes and restart the application.

---

## 3. Run the Spring Boot Backend

Using Maven:

```bash
mvn spring-boot:run
```

Alternatively, run:

```text
EmailWriterSbApplication.java
```

directly from IntelliJ IDEA.

The backend runs on:

```text
http://localhost:8080
```

by default.

---

# 🧩 Installing the Chrome Extension

The Chrome extension can be installed locally through Chrome's developer mode.

### Step 1

Open Google Chrome.

Navigate to:

```text
chrome://extensions/
```

### Step 2

Enable:

```text
Developer mode
```

### Step 3

Click:

```text
Load unpacked
```

### Step 4

Select the directory containing the extension's:

```text
manifest.json
```

### Step 5

Open or refresh Gmail.

The extension should now integrate with Gmail's reply composer.

---

## 📧 Usage

1. Start the Spring Boot backend.
2. Open Gmail.
3. Open an email you want to reply to.
4. Click Gmail's **Reply** button.
5. The custom **AI-Reply** button appears in the composer.
6. Click **AI-Reply**.
7. The extension extracts the relevant email content.
8. The content is sent to the Spring Boot backend.
9. The backend sends a prompt to Google Gemini.
10. Gemini generates a context-aware reply.
11. The response is returned to the Chrome extension.
12. The extension inserts the generated response into Gmail.
13. Review or edit the response.
14. Click **Send** when satisfied.

---

## 🔒 Security Architecture

The Gemini API key is kept on the backend rather than being embedded directly into the browser extension.

```text
Recommended Architecture

Chrome Extension
       │
       ▼
Spring Boot Backend
       │
       │ Gemini API Key
       ▼
Google Gemini API
```

The extension therefore does not need direct access to the Gemini API credential.

Embedding a private API key directly in client-side JavaScript would make it accessible to users who inspect the extension source.

For a production deployment, additional controls should be considered, including:

* Authentication
* Authorization
* Request validation
* Rate limiting
* HTTPS
* Centralized secret management
* Logging and monitoring

---

## 🧠 Engineering Concepts Demonstrated

This project demonstrates practical implementation of:

* Java backend development
* Spring Boot REST API development
* Generative AI API integration
* RESTful client-server communication
* Browser extension development
* Chrome Extension APIs
* DOM manipulation
* Gmail UI integration
* JSON request and response processing
* External API consumption using Spring
* Environment-based application configuration
* CORS handling
* API credential management
* Separation of client and backend responsibilities

---

## 🚧 Future Improvements

Possible improvements include:

* Gmail OAuth integration
* User authentication and authorization
* Conversation-aware reply generation
* More reply tones
* Reply length selection
* Custom prompt templates
* Regenerate response option
* Multiple AI-generated response suggestions
* User-specific writing styles
* Email response history
* Better loading indicators
* Improved exception handling
* API rate limiting
* Production deployment
* Automated backend testing
* Chrome extension testing
* CI/CD pipeline
* Centralized secret management

---

## 🎯 Project Objective

The primary objective of Smart Email Writer is to demonstrate how **Generative AI can be integrated into an existing user workflow instead of being implemented only as a standalone chatbot**.

By combining a Chrome extension with a Spring Boot backend and the Google Gemini API, the application provides AI-assisted email generation directly inside Gmail.

This architecture demonstrates how browser-side interaction, backend REST services, and external AI services can work together to build a practical AI-enabled application.

---

## 👨‍💻 Author

**Hiren Patel**

Computer Science Engineer
Java / Spring Boot Developer

GitHub: `https://github.com/hirenp6363-cell`

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐.
