# Orix

QR menu and ordering system for restaurants. The customer scans the code on the table, orders from their own phone, and the order lands on the dashboard and prints in the kitchen. No app to install, no menu to reprint.

`PHP` · `MySQL` · `QR ordering` · `WhatsApp reports`

> This repository documents the system. The source code, the database and the clients' data stay private and are not published here.

## The problem

Every café and restaurant prints paper menus. A price change means the whole menu is reprinted, or edited by hand with a pen. On a busy night the waiter cannot reach every table, so the order waits at the table and the kitchen hears about it late.

Offers exist, but the customer never sees them, and nothing brings them back to the same place. The paper menu also tells the owner nothing: not what sells, not what ran out, not whether the day made money.

## How it works

1. **The customer scans the code on the table.** The menu opens in the browser. Nothing to install, nothing to hand out.
2. **They order from their own phone.** Items, options and extras, with the table number attached to the order.
3. **The order is on the dashboard at once.** The kitchen sees it live, accepts it, and it prints on the thermal printer.
4. **The owner sees the day as it happens.** Orders, totals and statistics in the dashboard, and a report on WhatsApp.

## What it does

- QR menu for every table, no app to install
- A price change is live on every phone in a second
- Table orders go to the dashboard and print in the kitchen
- Dine-in, takeaway and delivery from the same screen
- Loyalty visits, coupons, points, timed offers and a spin wheel
- Reservations, waiter calls and bill requests from the same QR code
- Staff accounts by role, and one dashboard per branch
- One customer record across branches, so points and visits follow them
- Stock counts, with a warning before an item runs out
- A daily and weekly report on WhatsApp, without anyone sending it

Every place on it keeps its own data: its own menu, staff, orders and branches, on one installation.

## Before and after

| Before | After |
| --- | --- |
| Printed menus, reprinted for every price change | One edit, live on every phone, no reprint |
| Orders on paper, taken when a waiter is free | Every table orders for itself, and the kitchen prints it |
| Offers the customer never hears about | Offers on the phone, where the customer is already looking |
| A visit at one branch counts for nothing at the next | One record that follows the customer between branches |

## Stack

- **PHP** for the dashboard, the admin panel and the public menu
- **MySQL** as the single record behind the menu, the orders, the customers and the reports
- **QR ordering** per table, so each order carries its table and its branch
- **WhatsApp** for the automatic daily and weekly report to the owner

## Screenshots

![The orders board](screenshots/orders.png)

The orders board: table orders, waiter calls and bill requests, live as they arrive.

![Reports](screenshots/reports.png)

Reports: sales, orders and QR scans over 14 days.

![The menu editor](screenshots/menu.png)

The menu editor: categories, items, options and prices.

<table>
<tr>
<td><img src="screenshots/phone-menu.png" alt="The menu on a phone" width="240"></td>
<td><img src="screenshots/phone-order.png" alt="Ordering from the table" width="240"></td>
</tr>
</table>

The menu on a phone straight from the QR code, and ordering from the table with options, extras and the total.

Customer names and the ends of phone numbers are masked in these screenshots because they are real customers. The dashboard itself runs behind a login, so there is no public demo.

## Case study

The full write-up, with the same screens, is on the portfolio: [elhedery.com/work/orix](https://elhedery.com/work/orix/)
