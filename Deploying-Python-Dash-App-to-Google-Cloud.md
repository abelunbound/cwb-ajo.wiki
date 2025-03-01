
# Overview of the Process

## 1. Prepare your application for deployment
**a**. Expose Flask Server: Modify your app.py to expose the Flask server for Gunicorn:
<img width="690" alt="Screenshot 2025-03-01 at 16 03 38" src="https://github.com/user-attachments/assets/457386e2-291f-4b1e-abea-812be8bf40ff" />

**b**. Update Requirements: Ensure your requirements.txt includes all necessary packages:
<img width="675" alt="Screenshot 2025-03-01 at 16 11 41" src="https://github.com/user-attachments/assets/930cc915-57cc-4c4a-b17f-8dfecb1b87ba" />


**c**.[Configuration] Create app.yaml: This is the main configuration file for App Engine:
<img width="679" alt="Screenshot 2025-03-01 at 16 11 54" src="https://github.com/user-attachments/assets/e715c33e-9abb-418e-97a1-3b80a6b0066f" />

**d**.[Configuration] Create .gcloudignore (optional but recommended):

<img width="678" alt="Screenshot 2025-03-01 at 16 15 40" src="https://github.com/user-attachments/assets/d39e24ef-6aa1-482d-b753-550bd7034a16" />



xxx

xxx

xxx

## 2. Set up Google Cloud Project
**a**. Create a Google Cloud Project:

* Go to [Google Cloud Console](https://console.cloud.google.com/)
* Create a new project or select an existing one
* Note your project ID


**b**. Enable Billing:
* Ensure your project has billing enabled
* You can use the free tier credits if you're a new user


**c**. Enable App Engine API:
* Go to "APIs & Services" > "Library"
* Search for "App Engine Admin API" and enable it

3. Install and configure Google Cloud SDK
4. Create configuration files
5. Deploy your application
6. Verify deployment and test your app

- enable billing
- Enable API 
- Add app.yaml
- Set up CI/CD