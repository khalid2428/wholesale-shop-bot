# Wholesale Shop Bot

A Telegram bot in n8n for a wholesale shop. Staff write in everyday Sudanese Arabic, the bot saves to Google Sheets, and the manager gets reports every evening. No AI is used, so there is no cost per message.

[العربية](#بالعربية)

![The workflow in the n8n editor](images/workflow.png)

## What it does

| You write | The bot |
|---|---|
| `بعنا 2 قنلات ب 30 الف` | Saves the sale, updates the stock, tells the other managers |
| `وصل 10 قنلات` | Adds stock |
| `سعر الصرف 6000` | Turns the day's sales in pounds into dollars |
| `مصروف 15 دولار ترحيل` | Saves an expense |
| `رصيد قنلات` | Shows the stock and price |
| `جرد قنلات 40` | Corrects the stock after a count |
| `الغاء` | Cancels your last stock movement |
| `تقرير الشهر الفات` | Sends a report for any day, week or month |

It finds an item even when the name is spelled a little differently. If a message is unclear, it saves nothing and asks.

**Automatic messages:** a reminder at 9:15 pm if the exchange rate is missing, then the daily report at 9:40 pm. Weekly reports come on Friday, monthly ones on the last day of the month.

## Requirements

- n8n, reachable over HTTPS
- A Telegram bot from [@BotFather](https://t.me/BotFather), used only for this workflow
- A Google Sheets credential in n8n

## Install

1. Upload [`sheet/wholesale-shop-template.xlsx`](sheet/wholesale-shop-template.xlsx) to Google Drive, open it with Google Sheets, and choose **File > Save as Google Sheets**. Keep the tab and column names.
2. Copy the sheet id from its link: `docs.google.com/spreadsheets/d/SHEET_ID/edit`.
3. Import [`workflow/wholesale-shop-bot.json`](workflow/wholesale-shop-bot.json) into n8n.
4. Replace `YOUR_SHEET_ID` in all 11 Google Sheets nodes. It is quickest to replace it in the JSON file before you import.
5. Choose your Telegram and Google Sheets credentials in the nodes.
6. Publish, then **send `/start` to the bot right away**.

> **The first person to send `/start` becomes the manager.** To be safe, add yourself to the `المستخدمين` tab with the role `مدير` before you publish.

## People

Only people listed in the `المستخدمين` tab can use the bot. The manager adds them:

```
موظف|USER_ID|NAME
مدير|USER_ID|NAME
```

Anyone else who writes gets their own id back, to pass to the manager.

## Items

Add items from Telegram with `صنف|S01|اسم الصنف|15000`, or type them in the `الأصناف` tab. The unit column (`الوحدة`) can be `قطعة` or `دستة`, and the bot converts between them. The template has one test item to replace.

## Change it

| Change | Where |
|---|---|
| Time zone, closing time, weekly report day | First lines of **Build Response** |
| Hours the bot runs | **Every Day 21:40**. Keep it in step with the closing time |
| Words the bot understands | First lines of **Parse Command** |

## Limits

- Text messages only, one sale in each message.
- Two currencies: pounds (`باوند`) and dollars (`دولار`).
- The bot reads the whole sheet for each message, so it slows down as the sheet grows. Move old rows to another file, and record a count (`جرد`) afterwards.

## Author

Khalid Abdalmalik ([@khalid2428](https://github.com/khalid2428)). Released under the [MIT License](LICENSE).

---

<div dir="rtl">

## بالعربية

بوت تيليجرام لمحل جملة يعمل على n8n. يكتب الموظف بكلامه العادي، والبوت يحفظ في Google Sheets، ويصل المدير تقرير كل مساء. لا يستخدم ذكاءً اصطناعياً، فلا توجد تكلفة على الرسائل.

**التثبيت:**

1. ارفع قالب الشيت إلى Google Drive واحفظه بصيغة Google Sheets.
2. ضع رقم الشيت مكان `YOUR_SHEET_ID` في ملف الـ workflow ثم استورده.
3. أضف حساب تيليجرام وحساب Google Sheets.
4. انشره وأرسل `/start` فوراً، لأن **أول من يرسلها يصبح المدير**.

</div>
