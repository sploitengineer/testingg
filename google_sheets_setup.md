# Google Sheets API: Setup Guide

To allow our Python backend to securely stream data into a Google Sheet in real-time, we need a **Service Account**. This acts like a "bot user" that Google trusts to edit the file.

Follow these steps exactly to generate your free JSON key and prepare the spreadsheet.

### Part 1: Enable APIs
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. In the top-left dropdown, click **New Project**. Name it `Chatbot-Spreadsheet` and click Create. Make sure this new project is selected.
3. In the search bar at the very top, search for **Google Sheets API** and click on it. Click **Enable**.
4. Search for **Google Drive API** and click on it. Click **Enable**. *(We need this so the bot can discover the file).*

### Part 2: Create the Service Account JSON Key
1. In the left-hand menu, go to **APIs & Services > Credentials**.
2. Click **+ CREATE CREDENTIALS** at the top, and select **Service Account**.
3. Provide a name (e.g., `whatsapp-bot`) and click **Create and Continue**, then click **Done** at the bottom.
4. Under the **Service Accounts** list, click on the email address of the account you just created.
5. Go to the **Keys** tab.
6. Click **Add Key > Create new key**. 
7. Choose **JSON** and click **Create**.
8. A `.json` file will automatically download to your computer. Rename this file to `google_credentials.json` and put it directly into your `what_bot` project folder.

### Part 3: Create & Share the Google Sheet
1. Open your normal Google Account, go to Google Sheets, and create a **Blank spreadsheet**. Name it `NGO Chatbot Complaints`.
2. Open the `google_credentials.json` file you downloaded. Find the field called `"client_email"`. It will look something like `whatsapp-bot@project-123.iam.gserviceaccount.com`. **Copy this email address.**
3. Go back to your new Google Sheet, click the big **Share** button in the top right.
4. Paste the bot's email address in the box, make sure it is set as an **Editor**, and click **Send**. (If it warns you about sharing outside your organization, just click "Share Anyway").

> [!CAUTION]
> **Keep your JSON file safe!** 
> * Do not share the JSON file with anyone.
> * If you are pushing code to GitHub, ensure `google_credentials.json` is added to your `.gitignore` file so your secret keys don't get uploaded publicly.

Once you have completed these steps, let me know! I will write the python implementation code to connect to the sheet.
