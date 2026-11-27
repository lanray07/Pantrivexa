# Pantrivexa privacy information

Effective 27 November 2026. Publisher and controller: **Lanray**.

## Contact

For privacy, support or deletion questions, contact **banksmi@mail.com**. Do not post food records, photographs, passwords or other private information in a public GitHub issue.

## Information stored on your device

Pantrivexa stores household names, food records, dates, quantities, purchase values, shopping lists, preferences, photographs and movement history locally. No Pantrivexa account is required. The database uses SQLCipher encryption with a passphrase protected by Android Keystore. Photographs are app-private files and are not separately encrypted by Pantrivexa. The application contains no advertising or analytics SDK. Android cloud backup is disabled.

## Optional camera and speech features

Camera and microphone permissions are requested when you choose the corresponding feature. Packaging photographs remain in app-private storage. English text recognition runs locally; reviewed text can be copied to notes. Pantrivexa does not save microphone recordings. Your selected device speech service may process audio or spoken text externally according to its own terms. Language support and network requirements depend on that service. Typed input remains available.

## Optional network services

With your consent, barcode lookup sends the approved barcode to Open Food Facts over HTTPS. It does not send your photographs, household names, food dates or inventory. Product results are cached locally for up to 24 hours and require review. They do not establish expiry dates or food safety.

Online AI meal suggestions are disabled in this release. Offline meal templates run on your device.

Optional Premium purchases, product prices and restoration communicate with Amazon under Amazon's privacy terms. Payment details are handled by Amazon; Pantrivexa does not receive your card details. To verify a purchase or restoration, the app sends Amazon's user identifier, receipt identifier, a random installation identifier and a one-use random request value over HTTPS to Pantrivexa's receipt service, hosted by Cloudflare Workers. That service checks the receipt with Amazon and returns a signed entitlement. Inventory, photographs, shopping lists and household names are not sent to this service.

The receipt service stores SHA-256 hashes of the receipt and Amazon user identifiers, the product identifier, entitlement status, verification time and test/production status in a dedicated Cloudflare D1 database configured in the EU. Raw Amazon identifiers are used during verification but are not stored in that database. The installation identifier and request value are not stored there. A short-lived hash of the connecting IP address supports rate limiting. Cloudflare necessarily processes network information to provide hosting and security; its infrastructure and Amazon's services may process information outside your country. Hosting, Amazon, your chosen speech service and your email provider operate under their own privacy terms. We do not sell your information or use it for advertising.

Local storage supports the features you choose. Optional barcode lookup and voice use follow your in-app choices and device permissions. Purchase verification is necessary to provide the optional purchase and prevent misuse; support correspondence is used to respond to your request. Where applicable, these activities rely on performance of the requested service, consent for optional features, and legitimate interests in security and support. You can turn off optional services in settings; withdrawing a choice does not undo earlier processing.

## Exports and encrypted backups

CSV, PDF and text exports contain the records you choose to export. They leave app-private storage only through a confirmed export or share flow. Recipients and other applications may retain exported files. Plain exports can be read by anyone with access to them.

Password-protected portable backups encrypt included households, records, reminder rules and photographs with AES-GCM. Device preferences and store entitlements are excluded. Keep your password securely; it cannot be recovered by Pantrivexa. Restoring a backup replaces local records after confirmation.

## Retention and deletion

Records stay on your device until you edit or delete them. In Pantrivexa, open **More → Privacy & data → Delete all local data**, then confirm. This removes local households, food records, history, shopping information, preferences, private attachments and the product cache. Uninstalling also removes private app data. Exported copies and backups must be deleted separately from their chosen destinations. A device-level or forensic erasure guarantee is not provided.

There is no Pantrivexa server inventory or cloud account. Purchase-verification records are automatically removed after 180 days without verification when inactive, or after 730 days without verification in all cases. Expired rate-limit hashes are cleared by a job scheduled every ten minutes. Cloudflare's infrastructure retention is governed by its own terms. An active purchase can create a new verification record when restored or checked again.

For deletion of a purchase-verification record, copy the **PVX-…** purchase support reference from **More → Privacy & data** before deleting local data and email it to banksmi@mail.com. We may ask for enough information to verify your request. This reference identifies the hashed receipt record, not payment details. Deletion of our verification record does not refund or erase Amazon's purchase history. See [data deletion](DATA_DELETION.md).

Support correspondence is retained as needed to resolve your request and meet applicable obligations; you can request its deletion. Email providers may retain copies under their own policies. Depending on your location, you may have rights of access, correction, deletion, restriction, objection or portability, withdrawal of consent, and complaint to your local data-protection authority. Contact banksmi@mail.com to exercise applicable rights. We will explain any identification requirement or lawful reason that prevents a request from being fulfilled.

## Device security and intended audience

Optional app lock uses the device's credential confirmation screen. Its availability depends on a configured secure screen lock and device support. Protect your device and exported copies appropriately. The proposed store target is adults managing household food; the app does not require children's information.

## Changes

We will update this page and its effective date when our data practices change. Review this page before using a newly introduced optional network service.
