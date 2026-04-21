# GitHub-Organization-Repository-Setup

This section demonstrates how to create a GitHub organization, generate authentication credentials, clone a repository, and push code.

---------------------------------------------------------------------------------------------------------

## 1. Create GitHub Organization

1. Go to GitHub
2. Click your profile icon → **Your organizations**
3. Click **New organization**
4. Choose a plan (Free is sufficient)
5. Enter:
   * Organization name
   * Email address
6. Click **Create organization**

---------------------------------------------------------------------------

## 2. Create Repository in GitHub Organization

1. Inside the organization, click **New Repository**
2. Enter:
   * Repository name
   * Visibility (Public or Private)
3. Click **Create repository**

------------------------------------------------------------------------------------

## 3. Generate GitHub Personal Access Token

1. Go to **Settings**
2. Navigate to **Developer Settings**
3. Click **Personal Access Tokens**
4. Generate a new token
5. Set:
   * Name
   * Expiration
   * Permissions: **repo (full control)**
6. Copy and store the token securely

---------------------------------------------------------------------------------------------------

## 4. Clone GitHub Repository

1. Copy the HTTPS URL:
https://github.com/<org-name>/<repo-name>.git

2. Open MobaXterm and navigate to your working directory

3. Run:
git clone https://github.com/<org-name>/<repo-name>.git

4. Authenticate when prompted:
   * **Username:** your GitHub username
   * **Password:** paste your GitHub Personal Access Token

----------------------------------------------------------------------------------------------------

## 5. Verify and Push to GitHub

1. Navigate into the repository:
cd <repo-name>


2. Add and commit changes:
git add .
git commit -m "Initial commit from GitHub org repo"


3. Push to GitHub:
git push origin main


4. Go back to GitHub and confirm your changes are visible in the repository


---------------------------------------------------------------------------------------------------

## Summary

You have successfully:

* Created a GitHub organization
* Created a repository within the organization
* Generated and used a Personal Access Token
* Cloned the repository locally
* Pushed code from your local environment to GitHub

-----------------------------------------------------------------------------------------------------------------

<img width="827" height="336" alt="image" src="https://github.com/user-attachments/assets/508c2555-5a24-49e6-8f2f-e5049f74822a" />

-----------------------------------------------------------------------------------------------------------------------------------

## Author

Monica Agwu

*Cloud Engineering & DevOps

https://www.linkedin.com/in/agwumonica/
