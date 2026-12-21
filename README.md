# SoapDeck Scoop bucket

Install [SoapDeck](https://soapdeck.dev), the desktop client for SOAP web services, with [Scoop](https://scoop.sh):

```powershell
scoop bucket add soapdeck https://github.com/soapdeck/scoop-bucket
scoop install soapdeck/soapdeck
```

Update with `scoop update soapdeck`. Remove with `scoop uninstall soapdeck`.

## Maintainers

`bucket/soapdeck.json` checks GitHub for new SoapDeck releases. After a release, update the manifest from a clone of this repo and commit the result:

```powershell
& "$(scoop prefix scoop)\bin\checkver.ps1" -App soapdeck -Dir bucket -Update
```
