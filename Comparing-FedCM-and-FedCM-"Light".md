## Functionality

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| when token* creation occurs | IDP page | RP page |
| token* lifetime | until overwritten by the IDP | API-call duration |
| where tokens* are stored | in the browser | not stored |
| login status endpoint | `navigator.credentials.store` | `navigator.login.setStatus` | 
| round trips to IDP to show UI | 0 or 1 | 3 |
| allow Storage Access autogrant | yes | yes |
| account chooser UI hints | stored in-browser, with lifetime specified by IDP | dynamically fetched |
| multiple IDPs supported | yes | yes** |
| BYO-IDP supported | yes | yes** |
| IDP HTTP endpoints | 0 or 1 that replies 200 OK to RPs in the Origin Header | 3 or 4 custom endpoints |
| .well-known file required | no | yes, on eTLD+1 |
| UI shown | account picker | account picker, ToS/PP dialog |
| account picker control by IDP and RP | icon and name*** | picture, name, email, given name, "context", domain hint, login hints, optional ToS/PP bypass, color, background color, identity provider icon, identity provider name | 



\* tokens are just arbitrary IDP data.

\*\* proposed extension

\*\*\* If you want more control, it is advised you show website-specific information in the icon/name and use an IDP page to present auth choices.

## Privacy Implications

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| Works without 3PC | yes | yes |
| Allows navigational tracking | yes | no |
| Timing attack | only via navigation* | yes |
| IDP can not learn about RP until the user selects it | only via navigation* | yes |
| Lifetime of IDP-RP-Linkage | until  `navigator.credentials.preventSilentAccess` is called (should RP logout) | forever |

\* the navigation is the equivalent of a window.open call initiated by the RP