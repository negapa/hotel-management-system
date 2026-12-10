# Hotel Management System

A desktop application written in Java with Swing for running a small hotel. It keeps the guests, rooms, bookings and orders
in a local SQLite database (through JDBC) and handles check-in, check-out and the bill.

## Description
The main window (`ControlPanel`) is split into these parts:
- **Booking Diary:** make a new booking for a guest, with the room, the number of guests and the check-in and check-out
  dates, and see the bookings.
- **Customer Info:** add guests (name, address, contact number, type) and search for them by name.
- **Rooms:** the rooms of the hotel and which of them are available.
- **Food** and **Other Items:** the menu and the extras that guests can order during their stay.
- **Check Out and payment:** the bill for a stay, made of the room rent and the orders, with an optional discount and the
  payment method.

## Code layout
| Folder | What is in it |
|---|---|
| `src/I3/Classes` | The data classes: booking, room, customer, order, payment and so on |
| `src/I3/DatabaseOperation` | The code that reads and writes the SQLite database |
| `src/I3/TableModel` | The table models and cell renderer used by the booking tables |
| `src/I3/UI` | The Swing windows (`ControlPanel` is the main one) |
| `src/resources`, `res` | Icons and images |
| `lib` | The libraries the project uses (see below) |
| `hotel.sqlite` | The database, with a few sample guests, rooms and bookings |

## Running it
Requires a JDK, version 8 or newer.

**With NetBeans:** open this folder as a project (it is a NetBeans project) and run it. The main class is `I3.UI.ControlPanel`.

## Libraries
The jar files in `lib` are added to the project's classpath:

| Library | Used for |
|---|---|
| `sqlite-jdbc` | The JDBC driver for the SQLite database |
| `rs2xml` | Filling the tables of the windows from the results of a query |
| `jcalendar` | The date chooser |
| `joda-time` | Dates and the number of days between two dates |
| `swingx` | Auto-complete in the combo boxes |

## Notes
This was a group project for AP course.