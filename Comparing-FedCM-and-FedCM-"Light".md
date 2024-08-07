## Functionality

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| when token* creation occurs | IDP page | RP page |
| token* lifetime | until overwritten by the IDP | API-call duration |
| where tokens* are stored | in the browser | not stored |
| login status endpoint | `navigator.credentials.store` | `navigator.login` | 
| login
* tokens are just arbitrary IDP data.

## Privacy Implications

| | FedCM "Light" | FedCM |
| --- | --- | --- |
| Works without 3PC | yes | yes |
| Allows navigational tracking | yes | no |
| Timing attack | yes | yes |
| Lifetime of IDP-RP-Linkage | until the credential is ineffective or `navigator.credentials.preventSilentAccess` is called (should be IDP and RP logout respectively) | forever |


## Additional Information

| | FedCM "Light" | FedCM |
| --- | --- | --- |
|  | | |