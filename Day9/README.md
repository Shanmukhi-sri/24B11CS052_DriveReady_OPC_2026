# Day 9 – Connecting AI Agents to the Real World 🚀

## AI Agents Workshop | Level 4 Capstone

### 📌 Overview
Day 9 focuses on connecting the AI Agent team built on Day 8 to real-world applications. The project integrates Telegram for customer interaction, Google Sheets for order storage, and Gmail for sending invoice copies.

The main concept is to keep the existing AI agents unchanged while adding external integrations through adapters.

## 🎯 Topics Covered

1. **From Terminal to the Real World**
   - Understanding capstone architecture.
   - Connecting AI agents with external services.
   - Introduction to the Adapter Design Pattern.

2. **Telegram Bot Integration**
   - Creating a Telegram bot using BotFather.
   - Generating and securely storing bot tokens.
   - Handling messages using CommandHandler and MessageHandler.
   - Using `run_polling()` to receive messages.

3. **Async and Await**
   - Understanding asynchronous programming.
   - Using `async def` and `await`.
   - Using `asyncio.to_thread()` to execute slow synchronous operations without blocking the bot.

4. **Owner Approval System**
   - Getting Telegram Chat IDs.
   - Creating inline keyboard buttons.
   - Implementing Approve and Decline options.
   - Resuming paused workflows using LangGraph `Command(resume=...)`.
   - Restricting approval access to the owner.

5. **Google Sheets Integration**
   - Creating a Google Cloud project.
   - Enabling Google Sheets API and Google Drive API.
   - Creating a service account.
   - Connecting Python with Google Sheets using `gspread`.
   - Saving approved orders as spreadsheet rows.

6. **Gmail Integration**
   - Enabling 2-Step Verification.
   - Generating a Gmail App Password.
   - Sending invoice emails using `smtplib`.
   - Using SMTP_SSL
