# Data Model
![](https://github.com/sethcarroll/carroll-seth-webdev/blob/master/DiceRole%20UML%20Design.png)





## Users
1. Game Masters (Admins): Game Masters are fully functional users, like Players, but additionally can commit CRUD actions on other users, who are their party member players, as well as on all content created by Players.
2. Players: Players are members of a party. They can create Campaigns and Players within those Campaigns, and can commit full CRUD actions on those they create, as well as on their user profile.
3. Anonymous: Anonymous users who access the Home Page can use the Dice Roll feature of the website as a public utility, but access to party and user features, as well as advanced features such as entertainment, require logging in.

## Campaigns and Characters

* Campaigns are adventures the players can participate in. They have titles and descriptions summarizing their story.
* Characters are the players avatars in the campaign. They have complete profiles of name, age, height, weight, race, class, and level, and a section of text for their personal backstory.

## Log Messages
The party of Players and the Game Master can interact and communicate, discussing and recording the events that transpire in their gameplay through Log Messages. Log Messages appear in a chat stream that is accessible to all players. Players can write, update, and delete their own contributions. Admins can delete any and all messages.



## Dice Roll
This utility calls an API that returns a Dice Roll of selected inputs. All three types of users can select a type of die from a standard set of 7 (d4, d6, d8, d10, d12, d20, d100), and a number of these dice to roll and they will receive the outcome of those rolls.

## Album Music Search
Game Masters and Players can search Last.fm for albums they would like to listen to, either for their personal enjoyment or to accent the playing environment. After selecting an album from the search results, they will be displayed Album details of the Album and Artist names and a link to access the album on Last.fm.










