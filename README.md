# Baobag 包包

**Every order, in the right bag.** Baobag helps a small shop take orders ahead, pack them by number and hand each one over on the day.

### [Try the demo](https://qianyu0518.github.io/baobag-demo/)

No sign-up. Be the shop owner or the staff in three sample shops. What you try stays in your own browser.

[![The Baobag start page](cover.jpg)](https://qianyu0518.github.io/baobag-demo/)

## Why I made it

Before every Chinese New Year, my family sells tofu to order. About a hundred orders came in through WhatsApp and on paper, then went into an Excel file. I built one system to replace all three. Baobag is that system made general, so any small shop could use it.

## What it does

| Take orders | Pack by number | Hand over |
| --- | --- | --- |
| ![New order](pictures/form-en.webp) | ![Orders of the day](pictures/bakery-phone-en.webp) | ![Staff screen](pictures/staff-en.webp) |

- **Orders by day:** a calendar, search across every day, and customers who fill themselves in
- **Closing a day:** every order gets its final number, and the list says exactly what to make
- **Packing list:** what goes in each numbered bag, for the screen, on paper or in Excel
- **Handover:** staff find the number, take the cash and tap once, with ten seconds to undo
- **Reports:** a day's money, and sales by day, week, month or year
- **English and 中文**, on a phone, a tablet or a computer
- **Set up per shop:** wholesale, paying later, staff accounts, when numbers are given, currency and colours

![A bakery's orders](pictures/bakery-pc-en.webp)
![A kuih stall's packing list](pictures/kuih-pc-en.webp)

## How it's built

- **TypeScript** throughout, with **React** and **Tailwind CSS** for the screens
- **Hono** on **Cloudflare Workers** for the server, and one **SQLite** database per shop, so one shop can't read another's orders
- **The server decides:** totals, numbers and permissions are worked out there, and money is kept in whole cents
- **Automatic tests** for money, numbering, handovers and who may see what

**This demo has no server to talk to.** The same server code runs inside the page, on SQLite compiled to WebAssembly and saved in the browser. That way the demo follows the real rules instead of a second, made-up set. The server tests that apply here pass on this version too.

## About this repository

It holds the finished demo, not the source code. If you'd like to see the code, for example for a job application, please get in touch through my GitHub profile.

Every shop, name and order in the demo is made up, and the phone numbers come from a range reserved for fiction.

© 2026 QianYu0518. All rights reserved. The open-source parts keep their own licences, listed in [licenses.md](licenses.md). Icons are Google's Material Symbols (Apache 2.0).
