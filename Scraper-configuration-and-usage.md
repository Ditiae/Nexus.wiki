In order to use the scraper for collecting mod information, you need to follow the below steps.

**1 -** Obtain one or more Nexusmods API keys from [https://www.nexusmods.com/users/myaccount?tab=api](https://www.nexusmods.com/users/myaccount?tab=api). Use the field named `Personal API Key`. If you wish to use more than one API key to avoid ratelimiting delays, you must register multiple Nexus accounts. Each account requires a unique email address.

**2 -** Duplicate the file `settings.example.json` from the repository root and rename it `settings.json`. This is where all your credentials will be stored (the filename `settings.json` has been added to `.gitignore`, so your settings will not be pushed to the remote repo). Fill in the fields as follows (if you are only using one Nexus API key, leave it in the array anyway):

```json
{
    "api_key":["nexus API key one", 
        "nexus API key two", 
        "nexus API key three"],
    "auth_key": "internal API authentication key (ask Tom)",
    "api_url": "https://arch.tdpain.net/api/nexusmod/create/",
    "game": "skyrim",
    "range": [99142, 100250]
}
```

`api_url` should remain unchanged. When selecting a game to use, put the game domain name in the `game` field, and add the mod ID range into the `range` section, as shown in the example.

**3 -** Run the scraper! After each run, check the `error.log` file the script creates to check if the script stopped prematurely, and if so, why. Let Wealth or Tom know.
