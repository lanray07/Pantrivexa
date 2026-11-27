# Pantrivexa privacy information

Prepared 27 November 2026 for Pantrivexa 0.2.0. This file is a proposed public policy and requires publisher review before publication. It does not claim legal compliance or change the release status.

## Contact

For privacy, support or deletion questions, contact the Pantrivexa developer at **banksmi@mail.com**. Do not post food records, photographs, passwords or other private information in a public GitHub issue. The publisher must confirm its legal identity and any jurisdiction-specific contact requirements before public release.

## Information stored on your device

Pantrivexa stores household names, food records, dates, quantities, purchase values, shopping lists, preferences, photographs and movement history locally. No Pantrivexa account is required. The database uses SQLCipher encryption with a passphrase protected by Android Keystore. Photographs are app-private files and are not separately encrypted by Pantrivexa. The application contains no advertising or analytics SDK. Android cloud backup is disabled.

## Optional camera and speech features

Camera and microphone permissions are requested when you choose the corresponding feature. Packaging photographs remain in app-private storage. English text recognition runs locally; reviewed text can be copied to notes. Pantrivexa does not save microphone recordings. Your selected device speech service may process audio or spoken text externally according to its own terms. Language support and network requirements depend on that service. Typed input remains available.

## Optional network services

With your consent, barcode lookup sends the approved barcode to Open Food Facts over HTTPS. It does not send your photographs, household names, food dates or inventory. Product results are cached locally for up to 24 hours and require review. They do not establish expiry dates or food safety.

Online meal suggestions are disabled in the default build. A future configured HTTPS gateway would receive only eligible ingredient IDs, names and categories after consent. The operator must identify that gateway and its downstream processors before enabling it. Offline meal templates do not require this service.

Amazon product and purchase-restoration requests communicate with Amazon and use Amazon's store identity and purchase information. Inventory is not sent as part of these requests. Purchase activation remains disabled in this development version pending receipt verification and store testing.

## Exports and encrypted backups

CSV, PDF and text exports contain the records you choose to export. They leave app-private storage only through a confirmed export or share flow. Recipients and other applications may retain exported files. Plain exports can be read by anyone with access to them.

Password-protected portable backups encrypt included households, records, reminder rules and photographs with AES-GCM. Device preferences and store entitlements are excluded. Keep your password securely; it cannot be recovered by Pantrivexa. Restoring a backup replaces local records after confirmation.

## Retention and deletion

Records stay on your device until you edit or delete them. In Pantrivexa, open **More → Privacy & data → Delete all local data**, then confirm. This removes local households, food records, history, shopping information, preferences, private attachments and the product cache. Uninstalling also removes private app data. Exported copies and backups must be deleted separately from their chosen destinations. A device-level or forensic erasure guarantee is not provided.

There is no Pantrivexa server inventory or cloud account to delete. A support email may itself be retained by the email provider and the developer to respond to your request. Please send only the information needed for support. Questions about access, correction or deletion can be sent to banksmi@mail.com. Applicable rights depend on your location and require publisher review before release.

## Device security and intended audience

Optional app lock uses the device's credential confirmation screen. Its availability depends on a configured secure screen lock and device support. Protect your device and exported copies appropriately. The proposed store target is adults managing household food; the app does not require children's information.

## Changes

The publisher must review this information whenever data flows change and update the effective date when a public policy is approved. No new network service should be enabled without updating the disclosures.
