# Rollout notes: three new clinics

Kept by Odalys Brenn, clinic operations. Pellworth Physio is a fictional company, and every person
and clinic here is invented. All clinics open seven days a week. The new ones open March 1, 2027.

## Clinics

| Clinic | City | Time zone (from the manager's form) | Hours | Practitioners |
|---|---|---|---|---|
| Fernhollow (open since 2024) | Chicago, IL | Central | 08:00–17:00 | 5 |
| Quillbay | Boston, MA | Eastern | 08:00–17:00 | 4 |
| Larkmoor | Denver, CO | Mountain | 11:00–19:00 | 3 |
| Sandhollow | Phoenix, AZ | Mountain | 08:00–17:00 | 3 |

## Site notes

- **Quillbay:** parking is shared with the bakery next door. Two treatment rooms until April.
- **Larkmoor:** late hours are for commuters. The lift is out of service until mid-February.
- **Sandhollow:** the wall clocks are the old plug-in kind; the manager says they have never needed
  resetting in spring or fall. The card reader arrives February 20.

## Hosting

The booking service moves to the shared cluster with the launch: four worker processes behind the
load balancer, one PostgreSQL 16 database on default settings. Until now it has run as a single
process that handles one request at a time. Expected load is about 900 bookings a week. The web
client retries a request that takes longer than five seconds.

## Staging log

| ID | Entry | Status |
|---|---|---|
| S-1 | Confirmation text said "Fern Hollow". Should be one word. | Fixed |
| S-2 | Tried a 45-minute visit at Quillbay. Refused with "visits are 30 or 60 minutes". | Closed, as intended |
| S-3 | Booked March 16, 2027, 10:00 at Quillbay for a test patient whose profile is set to Europe/London. The confirmation says 14:00. London is five hours ahead of Boston, so I expected 15:00. | Open |
| S-4 | Booked 16:30 for 60 minutes at Fernhollow. Refused as outside opening hours. | Closed, as intended |
