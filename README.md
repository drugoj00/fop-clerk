[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/ · Telegram channel: https://t.me/FOP_clerk · More programs by the author (Telegram): https://t.me/PhoneInWindowSound

# FOP Clerk

A Windows program for Ukrainian sole proprietors (FOP) that fills in your tax reports for you. It takes the data from your income and expense journal and your profile, fills in the forms of the DPS electronic cabinet, counts deadlines and taxes, and before saving checks that the form edition is still current. You upload the finished file to the cabinet and sign it there yourself, or (Pro) submit it right from the program with the "Sign and submit" button. Everything runs on your computer; nothing is signed or submitted without your consent.

The program was formerly called FOP Helper.

⭐ If the program is useful, please star this repository: it costs nothing and helps other people find it.

## Download

**Version 2.0.** [FOP-Clerk-2.0.exe](https://github.com/drugoj00/fop-clerk/releases/download/v2.0/FOP-Clerk-2.0.exe) · [Releases](https://github.com/drugoj00/fop-clerk/releases)

SHA-256: `4bb0f7547515820ba131188afba7445059d8df7696b04c15b040d886e949deaa`

User guide: [in English](https://drugoj00.github.io/fop-clerk-guide-en.html) · [in Ukrainian](https://drugoj00.github.io/fop-clerk-guide-uk.html) · [in Russian](https://drugoj00.github.io/fop-clerk-guide-ru.html). It is also inside the program: Help, User guide (F1).

The installer is not yet signed with a publisher certificate: Windows may show a SmartScreen warning ("Unknown publisher"). Press "More info", then "Run anyway". Administrator rights are not needed to install.

## Features

Profile of the sole proprietor (single tax group 1-3 or the general system, VAT payer, employees)

Reports from your journal: single tax declarations with the SSC appendix, general system, VAT calculation; XML is checked against the official schema

177 forms of the DPS cabinet with appendices, tax invoices included: profile data is filled in for you, codes are picked from reference lists

Form search by words in Ukrainian or Russian, or by code

In the forms, electronic delivery, the document number and the signer's position are filled in for you

Before saving, the form edition is compared with the public form list of the DPS cabinet, and the program warns about a different edition

Invoices, acts and delivery notes as PDF with the details from your profile

Statements from a file (CSV, Excel, HTML table), and from the bank with your own key (PrivatBank, monobank, PUMB; read only) once, up to a month

Fixed asset register with depreciation and the income and expense book for the general system

Single tax income limit control, calendar of deadlines and reminders at startup

All your data in one backup file, restore, and a daily backup to a folder of your choice

Sign in to the DPS electronic cabinet with your key (the password is not sent anywhere; if you wish, it is remembered on this computer, encrypted by Windows) and fill the profile from the cabinet

Sign in to the DPS cabinet with PrivatBank's cloud signature (Privat SmartID): the sign-in is confirmed on your phone, the program never sees the password or the key

Interface in Ukrainian, Russian and English, light and dark themes

Tray icon with deadline reminders, start with Windows, minimize to tray

Daily reminder when your signature key is about to expire

Changes in the law on the start screen and as a notification

Profile data refreshes from the tax cabinet by itself (if you let it remember the password)

Form schemas update by themselves, nothing extra to install: 7-Zip is built into the program

Built-in user guide in the interface language (F1)

Updates from inside the program: it checks GitHub once a day, and installs only after you agree

AI tab (free): explains what to do and drafts a letter to the tax office. Works with your own account: Claude, ChatGPT, Gemini, DeepSeek, Grok, Mistral, OpenRouter or another compatible service. Paste your API key and pay the service you choose for your requests

DPS receipts: shows whether each filed report was accepted, lets you view, save and print the receipts and tells you when they arrive

### Pro version: 200 UAH a month or 2000 UAH a year (up to 5 FOPs, one computer)

Bought inside the program: Help, Pro licence, Buy or renew Pro. [Price, terms of sale and refund](https://drugoj00.github.io/fop-clerk-offer.html) (in Ukrainian).

"Sign and submit" button: the report with its annexes is signed with your key and submitted right from the program, after you agree

"Save to the cabinet" button: the finished document becomes a draft in the DPS cabinet; you sign and send it

Create tab: write in your own words what you need, the program shows the steps and opens the right form

Several FOPs in one program; a new FOP is added right from the DPS cabinet by your key file: the program reads the name, tax ID, address, activity codes and group itself

Bank check while the program is running (Pro): once an hour the program reads the statement and shows a small window by the clock when money arrives

Unlimited bank statements with your key, each entry marked with its bank and a daily bank check

Reporting for employees

Deadline reminders by Telegram and email, even when the program is closed

Income limit forecast: will it last to the end of the year

Foreign currency income at the NBU rate

Income book in Excel and PDF

Logo, signature and a payment QR code on invoices

## Screenshots

![Today](screenshots/en/01-today.png)
![FOP profile](screenshots/en/02-profile.png)
![Income](screenshots/en/03-income.png)
![Calendar](screenshots/en/04-calendar.png)
![Cabinet forms](screenshots/en/05-forms.png)
![Report](screenshots/en/06-report.png)
![Check window before submitting](screenshots/en/07-sign.png)
![Receipts](screenshots/en/08-receipts.png)

(The data in the screenshots is made up.)

## Requirements and limits

- The free part is for one FOP; more FOPs and the paid features need Pro
- Windows 10 (1809 or newer) or Windows 11, 64-bit; not from the Microsoft Store
- Internet is needed to check forms and to work with banks and the DPS cabinet; signing in to the cabinet needs Google Chrome, Edge or Opera (your default browser is used if it is one of them)
- Without your consent the program signs and submits nothing. Submitting from the program has been checked in the cabinet up to the signing button; a full submission is not verified yet. Check every report before filing; the program is not tax advice
- Receipt pop-ups after a real submission from the program and printing a receipt on a printer are not verified yet
- Documents prepared by the program, report row captions and form fields are in Ukrainian only
- Banks need your own access key from the bank; PrivatBank, PUMB and monobank connections have been tested; reading real monobank transactions is not tested yet
- The DPS cabinet accepts the single-tax declaration files (import and the cabinet check show no errors). Not verified yet: a full submission from the program, uploading a tax invoice and the full general-system declaration package to the cabinet, legal wording of the hints for every group and case, installation on all Windows editions

## Support the project

The program is free for one FOP. If it is useful you can support its development by card, Google Pay or USDT. For USDT use only the TRON network (TRC20): coins sent over another network are lost.

- By card or Google Pay (from 50 UAH): https://secure.wayforpay.com/button/bba92579a4647
- USDT (TRON TRC20): `TXk32CLkwJryTqhmkw6urcM5CacJgPsSpJ`

The source code is not published.
