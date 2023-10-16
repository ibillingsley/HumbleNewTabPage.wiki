Browsers block extension access to local files by default.  
Follow the instructions below to allow links to local files from the new tab page.
## Chrome, Edge, Vivaldi, etc.
Go to Manage Extensions > Details (or `chrome://extensions/?id=mfgdmpfihlmdekaclngibpjhdebndhdj`)  
and enable "Allow access to file URLs"

![chrome://extensions](https://github.com/ibillingsley/HumbleNewTabPage/assets/1782216/6c5782fd-9271-40b5-affb-b757264c0218)

## Firefox
Go to `about:config` and add the following string values:

| Name | Value |
| --- | --- |
| capability.policy.policynames | localfilelinks |
| capability.policy.localfilelinks.checkloaduri.enabled | allAccess |
| capability.policy.localfilelinks.sites | moz-extension://UNIQUE_ID_OF_ADDON_ON_YOUR_PC |


The last value should be the addon URL - **this is different on every PC**.  
You can find the addon URL at `about:debugging#/runtime/this-firefox`
![about:debugging](https://github.com/ibillingsley/HumbleNewTabPage/assets/1782216/e8b6279a-688e-4c96-980d-46af1c27c0c4)

The final config should look something like this (except for the addon URL which is different on every PC):
![about:config](https://github.com/ibillingsley/HumbleNewTabPage/assets/1782216/aeffc62d-367a-46a0-8c4b-659f5ef8bd0b)

