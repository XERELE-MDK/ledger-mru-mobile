# Privacy — how it works

[← All features](../README.md) · [Code walkthrough](CODE_WALKTHROUGH.md)

- **Internet for exchange rates only**: since 1.4 the app may download the public rates of EUR, USD and JPY, when you tap *Get the rate* or *Update*, or when a currency entry needs one. Nothing from your ledger is sent: the requests only ask for the rate list ([sources](https://github.com/XERELE-MDK/ledger-mru-flutter/blob/main/docs/currencies/FUNCTIONALITY.md#exchange-rates)). A book without currency accounts never connects. CI checks on every push that Internet is the only permission.
- No account, no ads, no analytics.
- Data lives in the app's private storage, in plain text, like the export file and the shared folder.

⚠️ Android may include this data in the phone's **Google backup** if it is turned on: the app does not forbid it.
