[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/ · Telegram channel: https://t.me/FOP_clerk · More programs by the author (Telegram): https://t.me/PhoneInWindowSound

# FOP Clerk

A Windows program for Ukrainian sole proprietors (FOP) that fills in your tax reports for you. It takes the data from your income and expense journal and your profile, fills in the forms of the DPS electronic cabinet, counts deadlines and taxes, and before saving checks that the form edition is still current. You only upload the finished file to the cabinet and sign it there. Everything runs on your computer; the program signs and submits nothing.

The program was formerly called FOP Helper.

⭐ If the program is useful, please star this repository: it costs nothing and helps other people find it.

## Download

**Version 1.0.** [FOP-Clerk-1.0.exe](https://github.com/drugoj00/fop-clerk/releases/download/v1.0/FOP-Clerk-1.0.exe) · [Releases](https://github.com/drugoj00/fop-clerk/releases)

SHA-256: `942fcf12e8e20caa5f2efcb66308a24fbc5e4185858e785b39b30438f5fb7fb5`

The installer is not yet signed with a publisher certificate: Windows may show a SmartScreen warning ("Unknown publisher"). Press "More info", then "Run anyway". Administrator rights are not needed to install.

## Features

Profile of the sole proprietor (single tax group 1-3 or the general system, VAT payer, employees)

Reports from your journal: single tax declarations with the SSC appendix, general system, VAT calculation; XML is checked against the official schema

177 forms of the DPS cabinet with appendices, tax invoices included: profile data is filled in for you, codes are picked from reference lists

Before saving, the form edition is compared with the public form list of the DPS cabinet, and the program warns about a different edition

Invoices, acts and delivery notes as PDF with the details from your profile

Statements from a CSV file, and from the bank with your own key (PrivatBank, monobank, PUMB; read only) once, up to a month

Fixed asset register with depreciation and the income and expense book for the general system

Single tax income limit control, calendar of deadlines and reminders at startup

All your data in one backup file, restore, and a daily backup to a folder of your choice

Sign in to the DPS electronic cabinet with your key (the password stays in memory only) and fill the profile from the cabinet

Interface in Ukrainian, Russian and English, light and dark themes

### Pro version: 200 UAH a month or 2000 UAH a year (up to 5 FOPs, one computer)

Bought inside the program: Help, Pro licence, Buy or renew Pro. [Price, terms of sale and refund](https://drugoj00.github.io/fop-clerk-offer.html) (in Ukrainian).

Several FOPs in one program

Unlimited bank statements with your key and a daily bank check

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

(The data in the screenshots is made up.)

## Requirements and limits

- The free part is for one FOP; more FOPs and the paid features need Pro
- Windows 10 (1809 or newer) or Windows 11, 64-bit; not from the Microsoft Store
- Internet is needed to check forms and to work with banks and the DPS cabinet; signing in to the cabinet needs Google Chrome, updating report schemas needs 7-Zip
- The program only prepares files: signing with a qualified electronic signature and filing are done by hand in the DPS electronic cabinet. Check every report before filing; the program is not tax advice
- Documents prepared by the program, report row captions and form fields are in Ukrainian only
- Banks need your own access key from the bank; PrivatBank, PUMB and monobank connections have been tested; reading real monobank transactions is not tested yet
- Not verified yet: uploading a tax invoice and declarations to the cabinet, legal wording of the hints for every group and case, installation on all Windows editions

## Support the project

The program is free for one FOP. If it is useful you can support its development by card, Google Pay or USDT. For USDT use only the TRON network (TRC20): coins sent over another network are lost.

- By card or Google Pay (from 50 UAH): https://secure.wayforpay.com/button/bba92579a4647
- USDT (TRON TRC20): `TXk32CLkwJryTqhmkw6urcM5CacJgPsSpJ`

The source code is not published.
