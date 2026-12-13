# API Keys: How to Store Them Safely

## 1. Introduction

API keys are unique codes used to authenticate applications when they communicate with external services. They help services identify which application is making a request and determine whether it has permission to access certain resources.

For example, when an application uses a weather API to retrieve weather information, it may need an API key to authenticate its request.

API keys should be treated like passwords. If someone gains access to your key, they may be able to use your account, access restricted services, or generate unexpected charges.

This guide explains how to store API keys safely, protect them when using Git and GitHub, and respond if a key is accidentally exposed.

## 2. What Is an API Key?

An API key is a string of characters provided by an API service to identify and authenticate an application.

**Example of a fictional API key:**

abc123xyz789examplekey

API keys are commonly used with services such as:

- OpenWeather API
- Google Maps API
- OpenAI API
- Stripe API

**Important:** Never use real API keys in documentation, screenshots, public repositories, or code examples.

## 3. What Is a .env File?

A .env file is a configuration file used to store environment variables, such as API keys, passwords, and other sensitive information.

Instead of writing an API key directly inside your source code, you can store it in a .env file and access it when your application runs.

### Step 1: Create a .env file

In your project folder, create a file named .env.

Add your API key using the following format:

```env
API_KEY=your_actual_api_key
```

### Step 2: Access the API key in your code

For a Python project, install the python-dotenv package using:

```bash
pip install python-dotenv
```

Then use the following Python code:

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("API_KEY")

print("API key loaded:", api_key is not None)
```

The load_dotenv() function loads variables from the .env file, while os.getenv() retrieves the API key.

This allows your application to use the key without directly writing it into your source code.

**Note:** A .env file is not automatically encrypted. It is still important to restrict access to it and never share it publicly.

## 4. Never Commit Secrets to GitHub

GitHub is a platform for hosting and sharing code repositories. When you push your project to a public repository, other people may be able to view its contents.

If you accidentally commit an API key, anyone who can access the repository may be able to copy and misuse it.

### What Should You Avoid?

- Never write API keys directly in your source code.
- Avoid storing an API key directly inside a Python variable.
- Never upload your .env file to GitHub.

### Use .gitignore

A .gitignore file tells Git which files and folders should not be tracked.

Create a file named .gitignore and add the following entry:

```text
.env
```

Your project structure should look like this:

```text
my-project/
│
├── app.py
├── .env
├── .gitignore
└── requirements.txt
```

Git will ignore the .env file when it is not already tracked.

**Important:** Adding .env to .gitignore does not remove it from Git if it was committed previously. You must remove it from tracking and rotate any exposed credentials.

### Verify Before Pushing

Before uploading your project, run the following command:

```bash
git status
```

Make sure .env is not listed among the files being committed.

## 5. What If an API Key Leaks?

Sometimes API keys are accidentally exposed through GitHub repositories, screenshots, shared code, or logs.

If this happens, act immediately.

### Step 1: Revoke the Exposed Key

Visit the API provider's dashboard and revoke or disable the compromised key.

Do not assume deleting the key from your code or repository makes it safe again.

### Step 2: Generate a New API Key

Create a replacement key through the API provider's dashboard.

### Step 3: Update Your .env File

Replace the old key with the new one.

### Step 4: Check for Unauthorized Usage

Review the API provider's usage logs, billing history, and account activity to identify suspicious requests or unexpected charges.

### Step 5: Remove the Exposed Secret

Remove the key from your source code and repository history where necessary.

If the key was committed to Git, deleting the latest version of the file is not enough. Previous commits may still contain it.

Rotate the key first, then clean the repository history if needed.

## 6. API Key Security Best Practices

Follow these practices to protect your API keys:

1. **Use environment variables:** Store sensitive credentials outside your source code.
2. **Use .gitignore:** Prevent .env files from being tracked by Git.
3. **Never share API keys:** Avoid posting keys in public repositories, screenshots, or messages.
4. **Use restricted permissions:** Give API keys only the permissions they actually need.
5. **Rotate keys regularly:** Replace keys according to your organization's security policy and immediately after suspected exposure.
6. **Monitor API usage:** Check for unusual activity and unexpected requests.
7. **Use secret managers:** For production applications, consider dedicated secret-management services instead of relying only on local .env files.
8. **Use separate keys:** Maintain different keys for development, testing, and production environments.

## 7. Conclusion

API keys are essential for connecting applications to external services, but they must be handled carefully.

Using .env files, configuring .gitignore, avoiding hardcoded credentials, and rotating compromised keys are fundamental security practices every developer should understand.

**Remember: An exposed API key should always be treated as compromised. Revoke it and generate a new one immediately.**

Protecting secrets is not just a coding practice; it is an important part of responsible software development.
