# Frida

Frida's recipes and wardrobe. The public site lives in `site/`, the admin
pages at `/admin`, and a small Azure Functions API in `api/` stores entries
and photos in Azure Blob Storage.

## Setup (once, in the Azure portal)

1. Create a **Storage account** (Standard, LRS is fine). Under
   *Security + networking > Access keys*, copy a **Connection string**.
2. Open the **Static Web App**, go to *Settings > Environment variables*
   (called *Configuration* on older portals) and add:
   - `STORAGE_CONNECTION_STRING`: the connection string from step 1
   - `ADMIN_PASSPHRASE`: the passphrase Frida will use at `/admin`
3. Save. To change the passphrase later, edit `ADMIN_PASSPHRASE` here.

Photos and entries are kept in a private `frida` container in that storage
account, which is created automatically on first use.

## The Frida Sparrow (chore tally)

`/sparrow` counts Frida's chores and money. Each dishwasher earns £1, money spent
or given is added by hand, and the balance can go below zero. Other chores are
counted but not paid. Anyone with the link can look, and adding or removing a
chore needs `ADMIN_PASSPHRASE`, which each device remembers. The 7 dishwashers
done before the tally existed are `DISHWASHERS_BEFORE` in `api/src/core.js`.

To give it its own address, such as `sparrow.example.com`:

1. In the Static Web App, open *Settings > Custom domains*, click *Add* and
   enter the full subdomain.
2. At the domain's DNS provider, add the CNAME record Azure shows: name
   `sparrow`, value the site's `...azurestaticapps.net` address.
3. Validate it in Azure. Any address starting `sparrow.` opens the tally.

It installs as a phone app: open the tally, then *Share > Add to Home Screen*
in Safari on iPhone, or *Menu > Add to Home screen* in Chrome on Android. Use
the address you want to keep, since the app stays tied to it.
