# Management Commands

**This Page is for the number of settings you can configure just for your server with Dionysus!**

The server permission `manage_server` or `administrator` is required to run these commands.

## General
| Command                   | Syntax                                                                    | Example
| ------------------------- | ------------------------------------------------------------------------- | --------------------------------- |
| *announce \<channel>      | Sets what channel broadcast messages should be sent to                    | *announce broadcasts              |
| *invite \<amount> \<role> | Adds an invite reward based on how many users were invited by the inviter | *invite 5 inviter                 |
| *booster \<day> \<role>   | Adds an booster reward based on how long a booster boosted the server for | *booster 120 super booster        |
| *livestream \<role>       | Sets what role to give when someone is streaming or live                  | *livestream live                  |
| *suggestions \<channel>   | Sets what channel server suggestions should be sent to                    | *suggestions suggestions          |
<br />

## Custom
| Command                   | Syntax                                                                    | Example |
| ------------------------- | ------------------------------------------------------------------------- | ------- |
| *custom \<type> \<role> \<position> \<amount> \<removal> \[tag] | Sets who can create an custom role or channel upon getting the defined role | *custom role booster ----- 0 true |

You can supply the type argument with any of the listed options to specify the custom type a member can create <br />
`role` :- Allows the member to create a custom role <br />
`text` :- Allows the member to create a custom text channel <br />
`voice` :- Allows the member to create a custom voice channel <br />

You may also supply position with a channel category to define where the custom channel will be created under if the type is an text channel/voice channel or if as a role to define what role the custom role will be created under.

If you want your members to be able to give their custom role/channel to others supply amount with a limit you desire, or 0 to disable the mechanism.

If you want the custom role to be deleted from them as soon as they lose the set required role, set removal to true, otherwise set it to false.