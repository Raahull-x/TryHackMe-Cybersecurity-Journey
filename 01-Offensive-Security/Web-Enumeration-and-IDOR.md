# Web Enumeration, Exposed Configuration Files & IDOR

**Platform:** TryHackMe  
**Category:** Web Application Security / Offensive Security  
**Focus:** Gobuster, Directory Enumeration, Information Disclosure, IDOR, Authentication and Authorization  
**Environment:** Authorized TryHackMe Lab

---

## 1. Introduction

Web applications contain different pages, directories, files and resources. Not all of them are necessarily visible through normal website navigation.

During this practical learning exercise, I explored how security testers discover hidden website resources, identify exposed configuration files and understand access control vulnerabilities.

The main topics covered were:

- Web content discovery and directory enumeration.
- Gobuster and directory brute forcing.
- Exposed configuration files.
- Information disclosure.
- IDOR (Insecure Direct Object Reference).
- Authentication vs Authorization.

## 2. Web Enumeration

Web enumeration is the process of discovering hidden directories, files and resources available on a web server.

A website might contain paths such as:

- `/admin`
- `/dashboard`
- `/login`
- `/backup`
- `/config`

These resources may not be linked on the main webpage but could still be accessible through their URLs.

Discovering these resources helps security testers identify potentially exposed areas of a website.

## 3. Directory Enumeration Using Gobuster

**Gobuster** is a command-line tool used for discovering directories and files on web servers.

It uses wordlists containing possible directory and filename combinations and sends HTTP requests to check whether those resources exist.

### Example: Directory Enumeration

```bash
gobuster dir -u http://target.thm/ -w /usr/share/wordlists/dirb/common.txt
```

### Example: Searching for Specific File Extensions

```bash
gobuster dir -u http://target.thm/ -w /usr/share/wordlists/dirb/common.txt -x env,txt,bak,php
```

### Understanding HTTP Response Codes

| Status Code | Meaning |
|---|---|
| 200 | OK – Request successful |
| 301 | Moved Permanently |
| 302 | Temporary Redirect |
| 403 | Forbidden – Access denied |
| 404 | Not Found |
| 500 | Internal Server Error |

A `200 OK` response indicates that the server successfully returned a response. It does not automatically mean that the resource contains sensitive information.

## 4. Directory Enumeration vs Pure Brute Force

Both techniques involve trying multiple possibilities, but they serve different purposes.

| Directory Enumeration | Pure Brute Force |
|---|---|
| Searches for hidden website directories and files. | Tries possible combinations of characters or values. |
| Uses wordlists of common paths and filenames. | Uses defined character sets or numeric combinations. |
| Example: Discovering `/admin` or `/config`. | Example: Testing numeric codes from `000` to `9999`. |
| Gobuster supports this activity. | Requires an appropriate tool or script for the target. |

**Important:** Gobuster is primarily a web content discovery tool. It is not a general-purpose password-cracking tool.

## 5. Practical Investigation – Exposed Configuration File

During the TryHackMe lab, I used Gobuster to investigate a target website.

### Step 1: Discovering the Admin Panel

I ran directory enumeration against the target URL using a wordlist.

The scan identified an admin panel that returned an HTTP `200 OK` response.

### Step 2: Searching for Configuration Files

Next, I searched for files with the `.env` extension.

```bash
gobuster dir -u http://target.thm/ -w /usr/share/wordlists/dirb/common.txt -x env
```

The scan identified an accessible `.env` configuration file.

### Step 3: Understanding the Exposed Information

Environment files may contain sensitive application configuration, including:

- Database usernames and passwords.
- API keys.
- Application secrets.
- Database connection details.

In the lab, the exposed configuration file contained credentials that helped demonstrate how sensitive information can be retrieved when files are not properly protected.

### Step 4: Security Impact

If configuration files are publicly accessible, attackers may obtain credentials or application secrets and potentially misuse them to access protected resources.

This is an example of **Information Disclosure caused by Security Misconfiguration**.

## 6. Understanding IDOR – Insecure Direct Object Reference

IDOR stands for **Insecure Direct Object Reference**.

It is an access control vulnerability that occurs when an application allows a user to access another user's data by manipulating a reference, such as a user ID, account number, order ID or document ID, without properly checking authorization.

### Example

Imagine a website displays account information through this URL:

```text
https://example.com/account?id=101
```

If changing the reference to another ID allows access to someone else's account without permission, the application may be vulnerable to IDOR.

```text
https://example.com/account?id=102
```

The underlying issue is not simply that the ID can be changed. The vulnerability exists when the server fails to verify whether the authenticated user has permission to access the requested resource.

## 7. Authentication vs Authorization

These are two essential concepts in web application security.

| Authentication | Authorization |
|---|---|
| Verifies who you are. | Determines what you are allowed to access. |
| Checks identity. | Checks permissions. |
| Example: Username and password. | Example: Access to a particular account or document. |
| Establishes an authenticated session. | Must be enforced when protected resources are requested. |

### Real-World Example

Imagine you log in successfully to a banking application.

- **Authentication:** The application verifies your username and password.
- **Authorization:** The application checks whether you are permitted to access a particular bank account.

Being successfully authenticated does not mean you are authorized to access every account on the website.

## 8. How IDOR Happens

Applications sometimes expose direct references in URLs or requests, including:

- User IDs.
- Account numbers.
- Invoice numbers.
- Order IDs.
- Document references.
- URL parameters.

If the server does not properly check permissions, manipulating these references may expose another user's information.

This can lead to:

- Unauthorized access to personal information.
- Exposure of financial or account details.
- Access to private documents.
- Data privacy violations.

## 9. Why Random IDs and Base64 Are Not Enough

Some applications attempt to make object references harder to guess.

### Random Identifiers

Instead of using sequential identifiers:

```text
/account?id=101
```

An application might use:

```text
/account?id=8f92a71c
```

Random identifiers make references harder to predict, but they do not prevent IDOR if server-side authorization is missing.

### Base64 Encoding

An application might encode an identifier using Base64.

However, Base64 is an encoding method, not encryption. Anyone who obtains the encoded value can decode it without a secret key.

**Key Point:** Random IDs and Base64 encoding may provide some obscurity, but neither replaces proper access control.

## 10. How to Prevent IDOR and Information Disclosure

Organizations should follow secure development practices:

**For IDOR Prevention**
- Verify authorization for every requested resource.
- Ensure users can access only their permitted accounts and documents.
- Apply role-based and resource-level access controls.
- Never rely only on hidden or unpredictable identifiers.
- Maintain secure session management.

**For Exposed File Prevention**
- Never expose `.env` files publicly.
- Store credentials and API keys securely.
- Configure web server permissions correctly.
- Restrict access to administrative panels.
- Regularly scan for publicly accessible sensitive files.
- Rotate credentials if they are accidentally exposed.

## 11. SOC Analyst Perspective

These vulnerabilities are also relevant to security monitoring and incident investigation.

A SOC Analyst should pay attention to:

- Repeated requests to hidden administrative paths.
- Unusual access attempts to configuration files.
- Requests for sensitive files such as `.env` and backup files.
- One authenticated session accessing multiple unrelated user resources.
- Unusual changes to account IDs or document references.
- Repeated HTTP `403` and `404` responses that may indicate enumeration activity.

These indicators should be investigated in context. A single unusual request does not automatically confirm an attack.

## 12. Key Takeaways

Through these practical exercises, I learned:

1. How web content discovery works.
2. How Gobuster helps identify hidden directories and files.
3. How HTTP response codes help interpret enumeration results.
4. How exposed `.env` files can lead to information disclosure.
5. How IDOR vulnerabilities occur through improper authorization checks.
6. The difference between authentication and authorization.
7. Why Base64 encoding and random identifiers do not guarantee security.
8. How secure server-side access control protects user information.

**Learning Outcome:** Understanding web enumeration, exposed configuration files, information disclosure, IDOR vulnerabilities and the importance of proper authentication and authorization.

**Lab Environment:** Authorized TryHackMe environment.

---

*Disclaimer: All practical testing and enumeration activities described here were performed in an authorized learning environment.*
