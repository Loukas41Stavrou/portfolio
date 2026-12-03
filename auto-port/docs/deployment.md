# Deployment and access

The catalogue and admin pages are both on `autoportcy.com`. I connected the domain in Cloudflare. Wrangler defines the Worker, static files and storage bindings. The Access policy is configured separately in Cloudflare.

| Request | How it is handled |
|---|---|
| Public catalogue at `/` | Cloudflare serves the frontend from the `public` directory. The browser requests the current listings from `/api/vehicles`. |
| `/api/*` and `/car/*` | Wrangler sends these paths to the Worker first. The Worker handles catalogue queries, image delivery and individual vehicle pages. |
| Admin interface and management API | The deployment procedure calls for path-based Cloudflare Access on the admin pages and admin API. This leaves browsing and submitting an enquiry open to visitors. |

## Storage bindings

The Worker uses `env.DB` to read and write structured records in D1 and `env.VEHICLE_IMAGES` to retrieve and store photo objects in the EU R2 bucket. A gallery URL points to an image route on the Worker, which reads the object using its binding. The production setup calls for keeping the bucket private.

These are the binding names used in the code. I've replaced the resource names and IDs with placeholders.

```json
{
  "main": "./src/index.js",
  "assets": {
    "directory": "./public",
    "binding": "ASSETS",
    "not_found_handling": "single-page-application",
    "run_worker_first": [
      "/api/*",
      "/car/*"
    ]
  },
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "<catalogue-database>",
      "database_id": "<database-id>",
      "migrations_dir": "migrations"
    }
  ],
  "r2_buckets": [
    {
      "binding": "VEHICLE_IMAGES",
      "bucket_name": "<photo-bucket>",
      "jurisdiction": "eu"
    }
  ]
}
```

## Admin writes

The Worker checks the identity supplied by Access. In the path-based setup it verifies the signature, issuer, audience and validity period of the Access token. The deployment procedure also configures an administrator email allowlist and enables writes after the sign-in check. That lets me deploy the admin interface before turning on inventory changes.

The signed-out browser check on 3 December 2026 showed two listings with photos on the homepage. Opening `/admin/` on the same domain brought up the Cloudflare Access sign-in prompt. [Live captures](../evidence/deployment.md)
