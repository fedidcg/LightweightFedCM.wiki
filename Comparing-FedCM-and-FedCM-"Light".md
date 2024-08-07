## Functionality

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| when token* creation occurs | IDP page | RP page |
| token* lifetime | until overwritten by the IDP | API-call duration |
| where tokens* are stored | in the browser | not stored |
| login status endpoint | `navigator.credentials.store` | `navigator.login` | 
| round trips to IDP to show UI | 0 or 1 | 3 |
| allow Storage Access autogrant | yes | yes |

\* tokens are just arbitrary IDP data.

## Privacy Implications

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| Works without 3PC | yes | yes |
| Allows navigational tracking | yes | no |
| Timing attack | only via navigation | yes |
| Lifetime of IDP-RP-Linkage | until  `navigator.credentials.preventSilentAccess` is called (should RP logout) | forever |


## Additional Information

| | FedCM "Light" | FedCM |
| --- | --- | --- |
|  | | |