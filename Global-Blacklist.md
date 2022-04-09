# Global blacklist

The Global Blacklist is an opt-out feature which prevents flagged users from joining your server. This is reserved for users who are significantly violating Revolt's ToS and are pending termination. In reality, it's unlikely that you will ever encounter this.

AutoMod will show a warning on a flagged user's infraction list:

![image](https://user-images.githubusercontent.com/26145882/162589967-c95e304d-11ff-4e03-a237-2d5e32066b5a.png)

Unless you're opted out, the user will get banned immediately upon joining:

![image](https://user-images.githubusercontent.com/26145882/162590015-c4cb0cf4-1c50-4f1c-b354-aea661dc383b.png)
![image](https://user-images.githubusercontent.com/26145882/162590074-109756af-5ef0-4f76-9b9c-7891303f73dd.png)

## Opting out

If you wish to disable this feature for your server, run the following command: `/botctl ignore_blacklist yes`.

## Transparency

Since I'm essentially elevating myself to platform moderation with this, I want to be as transparent as possible about it.
This will only ever be used if someone is posing a serious threat and if I'm not able to immediately contact a platform moderator.

You can always retrieve the complete list of flagged users via the API at https://automod-api.janderedev.xyz/stats/global_blacklist, and read the relevant source code ([botadm.ts](https://github.com/janderedev/automod/blob/master/bot/src/bot/commands/botadm.ts#L151=), [event_handler.ts](https://github.com/janderedev/automod/blob/master/bot/src/bot/modules/event_handler.ts#L53=)).
