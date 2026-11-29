# Help Desk Ticketing System + Knowledge Base

A small IT help desk, which I set up with GLPI in Docker to practice the full
support loop: a user reports a problem, I troubleshoot and close the ticket,
then write it up so the next person can fix it themselves.

## What's in here
- GLPI ticketing system running in Docker (GLPI + MariaDB)
- 4 ticket categories with 10 sub-categories, priorities, and two SLAs (Standard 8h, Urgent 2h)
- 13 simulated tickets based on common help desk issues (password resets, Outlook, printers, VPN, Wi-Fi, hardware)
- 8 knowledge base articles written for non-technical users
- Some tickets linked to the article that solves them

All tickets and users are made up. This is a lab, not a real company.

## Tools
GLPI, Docker, Docker Compose, MariaDB

## How to run it
1. Copy `.env.example` to `.env` and set your own lab passwords
2. `docker compose up -d`
3. Open http://localhost:8080 and run the GLPI install wizard

## Knowledge base
Plain-language articles in [kb-articles/](kb-articles/). Each one follows the same
shape: the problem, what to try first, and when to contact IT.



## Screenshots
![glpi dashboard](screenshots/01-glpi-dashboard.png)
![glpi categories](screenshots/02-glpi-categories.png)
![glpi-users](screenshots/03-glpi-users.png)
![kb with linked ticket](screenshots/07-KB-with%20linked%20ticket.png)
![tickets](screenshots/06-pending-and-closed-tickets.png)

## Related
My [Active Directory help desk lab](https://github.com/ShuvojitNandi/ad-helpdesk-lab)
covers the account and permissions side of these same issues.
