# Sending PRTG Alerts to Zoho Cliq

This guide explains how to send alerts from **PRTG Network Monitor** directly to **Zoho Cliq** using a custom bot and an incoming webhook handler written in Deluge.

---

## Overview
Flow:

---

## Steps

### 1. Create a Bot in Zoho Cliq
1. Go to **Zoho Cliq** > **Bots**.
2. Create a new bot (e.g., `PRTG Alert Bot`).

---

### 2. Create an Incoming Webhook for the Bot
1. Go to your bot's settings.
2. Enable **Incoming Webhook**.
3. Generate a **Webhook Token** (https://cliq.zoho.com/api/v2/bots/noczobotprtgdb/incoming?zapikey=**********).
4. Copy the **Webhook URL** — this will be used in PRTG.

---

### 3. Create a Notification Template in PRTG
1. Go to **Setup → Account Settings → Notification Templates**.
2. Click **Add Notification Template**.
3. Name it something like: `Send to Zoho Cliq`.
4. Enable **Execute HTTP Action**:
   - **URL**: Your bot's webhook URL (use `urlencode` for parameters).
   - **Method**: `POST`
   - **Content Type**: `application/x-www-form-urlencoded`
   - **Body**:
     ```
     &device=%device&senseor=%sensor&status=%status&message=%message&datetime=%datetime&lastvalue=%lastvalue
     ```

---

### 4. Add an Incoming Webhook Handler in Zoho Cliq
1. Go to **Bots** → Select your bot → **Incoming Handlers**.
2. Create a new handler (e.g., `PRTG Forward`).
3. Paste the script from `forward_handler.deluge` into the code editor.
4. **IMPORTANT**: Change the channel name `"netnegara"` to your own channel name.

---

### 5. Test the Integration
- Trigger a test notification from PRTG.
- You should see a formatted alert message in your Zoho Cliq channel.

---

## Notes
- `sensor` is extracted from URL-encoded parameters.
- Script supports both **JSON** and **urlencoded** formats.
- Make sure your PRTG server can reach Zoho Cliq's API endpoint.

---

## Files
- `forward_handler.deluge` — The Deluge script to process and forward PRTG alerts to a channel.
