# Importing and archiving auction cars

## Adding a car from Respect Motors

I open the car I want on Respect Motors and click **Import this car**. My browser extension opens a fresh **Add Vehicle** form in Auto Port and fills in the mileage, trim, engine size and auction grade. It uses the auction date as the expiry date. If the fuel type is unclear, the field stays blank so I can check it myself.

The photos download to my computer in one ZIP. I extract them, choose which ones to upload, enter the final customer price and review the form before saving. I keep the extension in the admin Tools page so I can install it from there.

![Admin Tools page describing the Vehicle Import Helper and its local photo ZIP download](../evidence/vehicle-import-helper.png)

## When the auction ends

A car with an expiry date of 3 October can stay on the site through 3 October UTC. From 4 October UTC, the catalogue and the car's own page both exclude it, even if the archive job hasn't run yet.

The Worker checks for expired listings at 17 minutes past each hour (`17 * * * *`) and when I open the admin vehicle list. It changes the D1 status to `unavailable`, clears `is_published` and updates the timestamp. I can still find the car under **Archived**. A listing with no expiry date stays as it is.

![Catalogue admin inventory with expiry dates and Archived status labels on vehicle rows](../evidence/admin-inventory.png)

The archive query was also checked in SQLite with four records. Only the one dated yesterday was archived. The ones dated today, tomorrow and with no date kept their status. Running the query again changed zero rows.
