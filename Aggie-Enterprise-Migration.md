# December-ish
* Ensure latest code is deployed to production
* Update config settings
* For Aggie Enterprise settings, use production site, but sandbox keys. This should result in any V2 Txns returning a Validated status which should leave it in the Scheduled status.
* Set config AggieEnterprise:BatchRequest to false until and unless they fix the JournalName issue with batching

# January
* Update config settings, use AE production keys