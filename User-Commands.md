**This Page is for the number of commands that members of a server can use with Dionysus!**

Some of these commands may have to be enabled by a server administrator first before they can be used. Refer to the [Management Commands ](https://github.com/SrS2225a/role-manager-bot/wiki/Management-Commands) page for more info.

## General
| Command                | Description                                                    | Example                         |
|------------------------|----------------------------------------------------------------|---------------------------------|
| *afk \[reason]         | Marks you as AFK                                               | *afk sleeping                   |
| *invites \[member]     | Shows info about how many members you invited or someone elses | *invites @Vendron#2001          |
| *inviteinfo \[member]  | Shows info about your invites or someone elses                 | *inviteinfo @Vendron#2001       |
| *rank \[member]        | Shows your ranking status or someones elses                    | *rank @Vendron#2001             |
| *suggest \<suggestion> | Makes a suggestion for the server                              | *suggest Add a counting channel |

## Apply
| Command        | Description                                                  | Example     |
|----------------|--------------------------------------------------------------|-------------|
| *apply \[list] | Allows you to create a application or view current questions | *apply view |

You can optimally supply the view argument with `view` to list all current application questions

## Leaderboard
| Command              | Description        | Example              |
|----------------------|--------------------|----------------------|
| *leaderboard \<type> | Shows top rankings | *leaderboard invites |

You can supply the type argument with any of the listed options to specify the type of leaderboard to show: <br />
`rankings` - Shows level rankings <br />
`invites` - Shows invite rankings <br />
`partnership` - Shows partner rankings <br />

To additionally navigate pages, use the reactions at the bottom of the message

## Custom
| Command                                   | Description                                               | Example                             |
|-------------------------------------------|-----------------------------------------------------------|-------------------------------------|
| *createcustom \<type> \<argument> \<name> | Creates your own custom role or channel                   | *creatcustom role #fabeed something |
| *editcustom \<type> \<argument> <\name>   | Edits your custom role or channel                         | *editcustom role #ffff00 Love       |
| *deletecustom \<type>                     | Deletes your custom role or channel that you have created | *deletecustom role                  |
| *givecustom \<action> \<type> \<member>   | Adds or removes your custom role or channel to someone    | *givecustom add role @Nyx#8614      |

You can supply the type argument with any of the listed options to specify what kind of custom role/channel you want: <br />
`role` - Creates a custom role <br />
`text` - Creates a custom text channel <br />
`voice` - Creates a custom voice channel <br />

Additionally, with givecstom, supply action with `add` to add your custom role/channel to the specified user, and `remove` to remove it

## Members
| Command              | Description                                     | Example        |
|----------------------|-------------------------------------------------|----------------|
| *members \[argument] | Displays Joins and Leaves over a 1 month period | *members joins | 

You can optionally supply the type argument with `joins` to just view joins, or `leaves` to just view leaves 