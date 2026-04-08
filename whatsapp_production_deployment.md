# 🚀 Going Live: WhatsApp Production Setup Guide

Transitioning from a test environment to a fully public, real phone number on the WhatsApp Cloud API requires a few critical configuration updates and business verifications. Here is the step-by-step guide to achieving your end goal.

---

## 1. Why is the bot not responding right now?

When you replaced the default Meta test number with your real business number, Meta generated a brand new set of identifiers for that specific number. Your Render server is currently trying to reply using the old "Test Phone Number ID", which is causing Meta to reject the outgoing messages.

### The Fix
1. Go to your **Meta App Dashboard**.
2. On the left menu, click **WhatsApp > API Setup**.
3. In the "Send and receive messages" section, select your newly added Real Phone Number from the drop-down.
4. Look below the drop-down and copy the new **Phone Number ID**.
5. Go to your **Render Dashboard > Environment Variables**.
6. Replace the value of `PHONE_NUMBER_ID` with the new one you just copied.
7. Restart your Render server. The bot should instantly start responding to you again!

---

## 2. Securing a Permanent Access Token

Currently, you might be using the temporary access token generated on the API Setup page. **This token expires every 24 hours.** To keep the bot running indefinitely, you must generate a permanent token.

> [!WARNING]
> Do not skip this step, or your chatbot will mysteriously stop working 24 hours from now!

1. Go to [Facebook Business Settings](https://business.facebook.com/settings).
2. On the left menu, go to **Users > System Users**.
3. Click **Add**. Name it `Chatbot System User` and assign it the **Admin** system user role.
4. Click on the newly created user, and click **Add Assets**. 
   * Select **Apps**, choose your Chatbot App, and turn on the **Full Control** toggle. Save changes.
5. Click **Generate New Token**.
   * Select your App.
   * **Choose Expiration:** Select **Never**.
   * **Permissions:** Scroll down and check `whatsapp_business_messaging` and `whatsapp_business_management`.
6. Click **Generate Token**. **Copy this long permanent token**.
7. Go to your **Render Environment Variables** and update your `ACCESS_TOKEN` with this new permanent token.

---

## 3. Opening the Bot to the General Public

To allow anyone in the world to message your bot without restrictions, you must complete Meta's formal compliance requirements.

### Phase A: Business Verification
Meta requires NGOs and businesses to verify their legal existence to prevent spam bots on WhatsApp. Unverified accounts face strict limits (e.g., only 250 conversations per day).
1. Go to [Facebook Business Settings > Security Centre](https://business.facebook.com/settings/security).
2. Under **Business Verification**, click **Start Verification**.
3. You will be asked to upload legal documents proving the NGO's existence:
   * Legal NGO Registration Certificate or Trust Deed.
   * Proof of Address (Utility bill, bank statement, or GST certificate).
4. Meta usually processes this within 1 to 3 business days. Once approved, your daily limit jumps to 1,000+ conversations.

### Phase B: Setup Payment Method
Although user-initiated support conversations are incredibly cheap (and you get 1,000 free per month), Meta **requires** a valid credit card on file to keep the public WhatsApp number active.
1. Go back to your **Meta App Dashboard**.
2. Click **WhatsApp > Configuration**.
3. Scroll to the bottom and click on **Manage your WhatsApp Business account**.
4. In the WhatsApp Manager, go to **Account Tools > Billing**.
5. Add a valid credit/debit card to the account. 

> [!NOTE]
> For NGOs, you will likely never exceed the 1,000 free monthly limits since user-initiated conversations are free, but Meta simply refuses to grant "Unrestricted Live" access until a billing method is linked.

### Phase C: Switch to LIVE Mode
To officially push the bot to the public:
1. Go to your **Meta App Dashboard**.
2. Find the toggle switch at the very top of the screen that says **App Mode: Development**.
3. **Toggle it to LIVE.** 

---

## 4. Transferring Ownership / Changing Admin Emails

A very common problem for NGOs is that a Meta Business Account gets tied to the personal Facebook account of whoever set it up. If that person leaves, the NGO could lose access to the WhatsApp number! 

**You do not "change" the email directly.** Instead, you invite an official organizational email (or another person) to become a co-Admin, and then that new Admin can remove the original person.

### The Step-by-Step Approach
1. Have the current admin log in to [Facebook Business Settings](https://business.facebook.com/settings).
2. On the left menu, select **Users > People**.
3. Click the blue **Add** button at the top right.
4. Enter the **official NGO email address** (e.g., `admin@cercindia.org`) or the email of the new person who should take over.
5. In the access panel, you **must** assign them **Full Control / Apps & Pages Admin access**. (Do not leave them as basic employees).
6. Click **Invite**.
7. An email will be sent to the official NGO address. The recipient must open it, log in with *their* personal Facebook account or a Facebook account created specifically for the NGO, and accept the invitation.
8. Once they accept, they are now a **Full Administrator** over the WhatsApp bot, the App, and the Business Portfolio.
9. **When the original employee leaves:** The new Admin can simply go back to **Users > People**, click on the departing employee's name, and click **Remove**. The NGO retains total control at all times!
