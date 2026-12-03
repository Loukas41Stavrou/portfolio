# Auto Port Cyprus

I source vehicles from Japan for customers in Cyprus who preorder through me. I'm still developing [Auto Port Cyprus](https://autoportcy.com/) to support that work. Customers can browse the cars I've listed, ask about one, or request a vehicle they'd like me to source.

I designed the application structure, set up Cloudflare Workers, integrated D1 for vehicle records and R2 for photos, and connected the custom domain. I used generative AI for the frontend HTML and JavaScript.

## Adding a car from an auction

When I find a car on Respect Motors, I use a custom browser extension to fill in the vehicle details and download its photos as a ZIP. I review the details, set the price for the customer, and choose which photos to upload. That saves me from typing out the listing and downloading each photo separately.

The extension also copies the auction date into the expiry field. Once that date passes, the car drops out of the public catalogue. A scheduled Worker then marks it as archived in the admin view, so I can still look it up. [Import helper and archive screenshots](docs/auction-automation.md)

## How the catalogue works

```mermaid
flowchart TD
    Admin["Admin saves a listing"] --> Worker["Cloudflare Worker"]
    Visitor["Visitor opens the catalogue"] --> Site["Static site on the custom domain"]
    Site -->|Catalogue and photo requests| Worker
    Worker -->|Vehicle records and image keys| D1["D1 database"]
    Worker -->|Photo uploads and reads| R2["R2 object storage"]
```

When I save a listing, the Worker validates the details and creates a vehicle record in D1. For each photo, it writes the file to R2 and saves its object key, display order and primary-photo flag in D1. If saving the photo details fails, the Worker tries to remove the file it just uploaded.

When a customer opens the catalogue, the browser requests `/api/vehicles`. The Worker returns published cars with an eligible status and a current or unset expiry date. The browser then loads the photos through the Worker in the order stored in D1.

[Cloudflare setup and admin access](docs/deployment.md) · [Database tables](docs/database.md) · [Public catalogue and sign-in screenshots](evidence/deployment.md)
