# Catalogue database design

I use D1 for the details customers search by, such as price and availability. Each gallery row also holds an R2 object key. That lets the site load the listing and put the photos in order before it downloads the images.

```mermaid
erDiagram
    vehicles ||--o{ vehicle_images : has
    vehicles |o--o{ enquiries : concerns
    vehicles {
        text id PK
        text reference UK
        integer final_price_cents
    }
    vehicle_images {
        text id PK
        text vehicle_id FK
        text object_key
        integer is_primary
    }
    enquiries {
        text id PK
        text vehicle_id FK
        text vehicle_reference_snapshot
    }
```

## What happens when a listing changes?

- I store the customer price in euro cents as a positive integer.
- Each photo belongs to one vehicle. Its sort order controls its place in the gallery, and a partial unique index allows at most one primary image per vehicle.
- Deleting a vehicle also deletes its image rows in D1. R2 object cleanup is a separate application operation. A vehicle enquiry can survive deletion because its foreign key becomes null and its saved reference continues to identify the original listing. Custom enquiries can exist without a vehicle.

These rules come from the first catalogue migration.

```sql
-- Within vehicle_images
FOREIGN KEY (vehicle_id) REFERENCES vehicles(id) ON DELETE CASCADE

-- Within enquiries
FOREIGN KEY (vehicle_id) REFERENCES vehicles(id) ON DELETE SET NULL

-- One primary photo per vehicle
CREATE UNIQUE INDEX vehicle_images_one_primary
  ON vehicle_images (vehicle_id)
  WHERE is_primary = 1;
```

In a local test with sample records and foreign keys enabled, SQLite enforced both rules. A second primary photo was rejected. Deleting the vehicle removed its image row and preserved the enquiry with a null vehicle ID and its saved reference.
