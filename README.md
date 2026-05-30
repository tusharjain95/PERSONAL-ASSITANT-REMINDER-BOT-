# **🤖 Ultimate Telegram Personal Assistant Bot**

Welcome to the setup guide for your personal, private, serverless Telegram Assistant\! This bot acts as your personal secretary—managing recurring reminders, one-off alerts, nested lists, and a live dashboard, all backed securely by your own Google Drive.

Follow this step-by-step guide to get your bot online in about 10 minutes.

## **🛠️ Prerequisites**

* A standard Google Account (for Google Sheets and Apps Script).  
* A Telegram Account.

## **📊 Step 1: Set Up Your Database (Google Sheets)**

Your bot needs a place to store its memory. We will use a standard Google Sheet.

1. Go to [Google Sheets](https://sheets.google.com/) and create a **Blank spreadsheet**.  
2. Name the file anything you want (e.g., Telegram Bot Database).  
3. Set your spreadsheet's Time Zone: Go to **File \> Settings** and ensure the **Time zone** matches your actual local time zone.

### **Create the Tabs and Columns**

Look at the bottom of the screen. You need exactly **two tabs** (sheets) with specific, case-sensitive names and headers.

**Tab 1: Reminders**

Rename the first tab to exactly Reminders. Type the following headers into Row 1:

| Column A | Column B | Column C | Column D | Column E | Column F |
| :---- | :---- | :---- | :---- | :---- | :---- |
| ID | Chat ID | Target Time | Message | Status | Frequency |

**Tab 2: Lists**

Click the \+ icon at the bottom left to add a second tab. Rename it exactly Lists. Type the following headers into Row 1:

| Column A | Column B | Column C |
| :---- | :---- | :---- |
| Chat ID | List Name | Item |

## **🔑 Step 2: Gather Your Telegram Variables**

Before writing code, you need two secret keys to connect Telegram to your script.

### **1\. Get your Bot Token**

1. Open Telegram and search for **@BotFather** (the official Telegram bot creator).  
2. Send the command /newbot and follow the prompts to choose a name and username for your bot.  
3. BotFather will give you a long string of characters called an HTTP API Token (e.g., 123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11).  
4. **Copy this Token and save it.**

### **2\. Get your Chat ID (The Gatekeeper)**

To prevent random people from using your bot, you need your personal Chat ID to authorize yourself.

1. In Telegram, search for **@userinfobot** or **@GetIDsBot**.  
2. Click **Start**.  
3. The bot will instantly reply with a numeric ID (e.g., 123456789).  
4. **Copy this Chat ID number and save it.**

## **💻 Step 3: Initialize Google Apps Script**

Now we give your Google Sheet a brain.

1. Go back to your Google Sheet.  
2. In the top menu, click **Extensions \> Apps Script**. A new coding window will open.  
3. Delete any starter code (like function myFunction() {}) in the editor.  
4. **Paste the entire Master Script** provided previously into the editor.  
5. At the very top of the script, plug in the two variables you gathered in Step 2:  
   * **Line 1:** const TOKEN \= 'PASTE\_YOUR\_BOT\_TOKEN\_HERE';  
   * **Line 2:** const AUTHORIZED\_USERS \= \[PASTE\_YOUR\_CHAT\_ID\_HERE\]; *(Do not use quotes for the Chat ID, just the numbers)*  
6. Click the 💾 **Save** icon (or press Ctrl+S / Cmd+S).

## **🚀 Step 4: Deploy and Connect (The Webhook)**

You need to publish this script to the internet and tell Telegram where to send your messages.

### **1\. Generate the Web App URL**

1. In the top right of the Apps Script editor, click the blue **Deploy** button, then **New deployment**.  
2. Click the gear icon ⚙️ next to "Select type" and choose **Web app**.  
3. Fill out the configuration exactly like this:  
   * **Description:** Bot V1 (or whatever you prefer)  
   * **Execute as:** Me (your email address)  
   * **Who has access:** Anyone *(Crucial\! Telegram needs access to ping it)*  
4. Click **Deploy**. Google will ask you to authorize access. Click **Authorize access \> Choose your account \> Advanced \> Go to project (unsafe)** and click **Allow**.  
5. Copy the generated **Web App URL** provided on the final screen.

### **2\. Set the Webhook**

1. Go back to your script editor. Scroll to the very bottom to find the setWebhook() function.  
2. Replace the placeholder 'YOUR\_DEPLOYED\_WEB\_APP\_URL' with the link you just copied.  
3. Look at the toolbar at the top of the editor. You will see a dropdown menu next to the "Debug" button. Select **setWebhook** from that list.  
4. Click **Run**.  
5. Look at the "Execution log" at the bottom of the screen. If it says {"ok":true,"result":true,"description":"Webhook was set"}, you are connected\!

## **⏰ Step 5: Automate the Reminder Loop**

Your bot can now receive messages, but it needs an alarm clock to check if it's time to send you a reminder.

1. In the left sidebar of the Apps Script editor, click the ⏰ **Triggers** icon (it looks like an alarm clock).  
2. Click the blue **\+ Add Trigger** button in the bottom right corner.  
3. Configure the trigger exactly like this:  
   * **Choose which function to run:** checkReminders  
   * **Choose which deployment should run:** Head  
   * **Select event source:** Time-driven  
   * **Select type of time based trigger:** Minutes timer  
   * **Select minute interval:** Every minute  
4. Click **Save**. (You may need to authorize your account one last time).

## **🎉 You're Done\!**

Go to Telegram, open a chat with your new bot, and press **Start**. Send /start to view the comprehensive syntax manual and start managing your digital life\!

**Pro-Tip for Future Updates:** If you ever change the code in the script editor, you MUST go to **Deploy \> Manage Deployments \> Edit (Pencil Icon) \> Select 'New Version' \> Deploy** for the changes to take effect on Telegram.

