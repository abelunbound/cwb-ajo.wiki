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

## 3. Install and configure Google Cloud SDK

a. Download SDK from [Google Cloud SDK ](https://cloud.google.com/sdk/docs/install) 

<img width="854" alt="Screenshot 2025-03-01 at 17 08 33" src="https://github.com/user-attachments/assets/6bb6c049-faee-4c52-8d90-358e9a06d5d7" />


b. Unzip/ unpack to this location

<img width="679" alt="Screenshot 2025-03-01 at 16 53 53" src="https://github.com/user-attachments/assets/1000d30a-bd68-4bd4-bfe3-a228281f6545" />


c. In Terminal on Mac OS go to directory holding the SDK

<img width="676" alt="Screenshot 2025-03-01 at 16 55 03" src="https://github.com/user-attachments/assets/289f884b-868f-4ba1-96d7-5d07f24691c6" />


d. Install the SDK
<img width="681" alt="Screenshot 2025-03-01 at 16 55 32" src="https://github.com/user-attachments/assets/0e7d2108-fb9c-4242-b200-4a648367d276" />


* Authenticate and Set Project:

## 4. Deploy your application
* Test locally with Gunicorn (recommended before deployment):
<img width="678" alt="Screenshot 2025-03-01 at 16 47 47" src="https://github.com/user-attachments/assets/ba1f243a-df31-4af1-908e-f08fa828a6b4" />


* Deploy to App Engine:
<img width="678" alt="Screenshot 2025-03-01 at 16 47 57" src="https://github.com/user-attachments/assets/34e96d4d-28d4-4c51-9ac1-5db2f601d87d" />

When prompted, select a region - choose one closest to your users
Wait for deployment - this typically takes a few minutes

## 5. Verify deployment and test your app
* Access your deployed app:

<img width="679" alt="Screenshot 2025-03-01 at 16 48 07" src="https://github.com/user-attachments/assets/91e56e56-64f7-4b50-b7d7-53283e9a64ad" />

This will open your default browser to your application URL, which will be:
https://YOUR_PROJECT_ID.appspot.com

Monitor your application:

Go to the [App Engine Dashboard](https://console.cloud.google.com/appengine)
View logs at "App Engine" > "Versions" > "Logs"