# Authentication with Google using Spring Boot OAuth2

A simple Spring Boot application that demonstrates **Third-Party Authentication using Google OAuth 2.0**. Users can securely log in with their Google account without creating a separate username and password. After successful authentication, they are redirected to a welcome page displaying their authenticated information.

---

# Features

- Google OAuth 2.0 Login
- Spring Security Integration
- OAuth2 Client Authentication
- Secure Login without storing passwords
- Welcome Page after Successful Login
- Logout Functionality
- Responsive User Interface
- Thymeleaf Template Engine
- CSS Styling

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Java 21 | Programming Language |
| Spring Boot 3.5.4 | Backend Framework |
| Spring Security | Authentication & Authorization |
| OAuth2 Client | Google Login Integration |
| Thymeleaf | HTML Template Engine |
| HTML5 | Frontend |
| CSS3 | Styling |
| Maven | Dependency Management |
| Google Cloud Console | OAuth Client Configuration |

---

# Project Structure

```
Third_party_authentication
│
├── src
│   ├── main
│   │   ├── java
│   │   │
│   │   └── com.example.demo
│   │       ├── config
│   │       │      SecurityConfig.java
│   │       │
│   │       ├── controller
│   │       │      HomeController.java
│   │       │
│   │       └── ThirdPartyAuthenticationApplication.java
│   │
│   └── resources
│       ├── static
│       │      └── css
│       │            style.css
│       │
│       ├── templates
│       │      index.html
│       │      welcome.html
│       │
│       └── application.properties
│
├── pom.xml
└── README.md
```

---

# Project Workflow

```
User
   │
   ▼
Spring Boot Home Page
   │
   ▼
Click "Login with Google"
   │
   ▼
Google OAuth Login Page
   │
   ▼
User Authentication
   │
   ▼
Google verifies credentials
   │
   ▼
Authorization Code
   │
   ▼
Spring Security
   │
   ▼
OAuth2 Authentication
   │
   ▼
Welcome Page
```

---

# How Google Authentication Works

## Step 1

The user opens

```
http://localhost:8080
```

The application displays the Login Page.

---

## Step 2

When the user clicks

```
Login with Google
```

Spring Security redirects the user to Google's OAuth Authorization Server.

---

## Step 3

Google asks the user to

- Select an account
- Enter password (if required)
- Grant permission

---

## Step 4

After successful authentication, Google sends an Authorization Code to

```
http://localhost:8080/login/oauth2/code/google
```

---

## Step 5

Spring Security exchanges the Authorization Code for

- Access Token
- ID Token

using Google's OAuth Server.

---

## Step 6

Spring creates an authenticated session.

---

## Step 7

The user is redirected to

```
/welcome
```

where the welcome page is displayed.

---

# OAuth2 Authentication Flow

```
+--------+                     +--------------------+
|  User  |                     | Google OAuth Server|
+--------+                     +--------------------+
      |                                  |
      | Login                            |
      |--------------------------------->|
      |                                  |
      | Google Login Screen              |
      |<---------------------------------|
      |                                  |
      | Enter Credentials                |
      |--------------------------------->|
      |                                  |
      | Authorization Code               |
      |<---------------------------------|
      |                                  |
+--------------------+
| Spring Boot App    |
+--------------------+
      |
      | Exchange Code
      |
      ▼
Access Token
      |
      ▼
Authenticated User
      |
      ▼
Welcome Page
```

---

# Google Cloud Configuration

## Create OAuth Client

1. Open Google Cloud Console

2. Create a Project

3. Configure OAuth Consent Screen

4. Create OAuth Client ID

Application Type

```
Web Application
```

---

## Authorized JavaScript Origins

```
http://localhost:8080
```

---

## Authorized Redirect URI

```
http://localhost:8080/login/oauth2/code/google
```

---

# application.properties

```properties
spring.application.name=Third_party_authentication

server.port=8080

spring.security.oauth2.client.registration.google.client-id=YOUR_CLIENT_ID

spring.security.oauth2.client.registration.google.client-secret=YOUR_CLIENT_SECRET

spring.security.oauth2.client.registration.google.scope=openid,email,profile
```

---

# Maven Dependencies

The project uses the following Spring Boot dependencies.

- Spring Boot Starter Web
- Spring Security
- Spring OAuth2 Client
- Thymeleaf

---

# Running the Project

Clone the repository

```bash
git clone https://github.com/yourusername/Authentication_with_Google.git
```

Go to project folder

```bash
cd Authentication_with_Google
```

Run

```bash
mvn spring-boot:run
```

Open

```
http://localhost:8080
```

---

# Screens

### Home Page

- Login with Google Button

---

### Google Login

- Select Google Account
- Authenticate User

---

### Welcome Page

Displays

- Authentication Successful
- Logged-in User Email
- Logout Button

---

# Advantages

- No password storage
- Secure OAuth2 authentication
- Faster login experience
- Trusted authentication provider
- Easy integration with Spring Security
- Easily extendable for GitHub, Facebook, Microsoft, etc.

---

# Future Enhancements

- Store authenticated users in MySQL
- JWT Authentication
- Role-Based Access Control
- User Profile Page
- Profile Picture Display
- Multiple OAuth Providers
- Session Management
- Dashboard

---

# Learning Outcomes

Through this project, the following concepts were implemented and understood:

- Spring Boot Project Setup
- Spring Security Configuration
- OAuth2 Authentication Flow
- Google OAuth Client Registration
- Redirect URI Configuration
- Thymeleaf Integration
- MVC Architecture
- Dependency Injection
- Authentication and Authorization
- Secure Third-Party Login

---

# Author

**Jerome Philip John**

B.Tech Computer Science Graduate

Spring Boot | Java | Backend Development | Cloud | DevOps | Machine Learning