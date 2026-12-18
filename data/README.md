# CAP1757 course data

## titanic.csv

A public historical list of 891 people who sailed on the Titanic in 1912, one row per passenger, with the names removed. Used for guided practice.

Columns: passenger_id (a number that identifies the row); survived (Yes or No); class (ticket class: 1, 2, or 3); sex (female or male); age (in years, 177 blank); siblings_spouses (brothers, sisters, husband, or wife aboard); parents_children (parents or children aboard); fare (price of the ticket in British pounds); cabin (cabin number, 687 blank); port (where the person boarded, 2 blank)

## helpdesk_raw.csv

The ticket export of Calle Ocho Managed IT, a fictional company, with its mistakes left in: 1,212 rows. Used in week 1.

Columns: the same 14 columns as helpdesk_tickets.csv, described below

## helpdesk_tickets.csv

The same tickets after cleaning: 1,200 rows, one per ticket, August 31 to November 27, 2026. Used from week 2 on, and to check your own cleaning in week 1.

Columns: ticket_id (identifies the ticket); opened_date (the day it was opened); weekday (Monday to Friday); opened_hour (the hour it was opened, from 8 to 17 on a 24-hour clock, so 15 means 3 PM); client (the business that asked for help); site (the city of that business); device (the equipment with the problem); category (the kind of problem); priority (High, Medium, or Low); technician (who worked on it); minutes (time to solve it, 14 blank); sla_minutes (the promised time limit in minutes: 60, 240, or 480); missed_sla (Yes when the team went over the limit); rating (the client's score from 1 to 5, blank when the client did not answer)
