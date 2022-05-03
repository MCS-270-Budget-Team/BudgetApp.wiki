Feel free to take any topic that is not marked as in progress. Anyone who picks any topic needs to write a detailed wiki on the design, create an issue and add the wiki to the issue. After discussions with the group and reaching a consensus, we can proceed toward implementation.

## Trophy and Achievement
The main idea of our project is to use gamification to help users regulate financial habits. We currently only have a level system and customizing option as a reward. In order to increase the user’s sense of achievement, we’d like to create a list of trophies for milestones and a cabinet to display the locked or unlocked user trophies. Additionally, most of the games have an achievement system, which contains challenges or interesting actions. Such functionality will largely increase customer stickiness.

## Avatar Upgrade
Currently, the avatar image is a reward as customizing option when the user level up. To increase the playability, we are thinking of adding evolution progress which associates the user’s financial status with the avatar image, similar to the Pokemon or Tamagotchi game.

## Authorization/Authentication and Database Management
We do not support encryption or authentication, but it is important to protect users’ privacy. It involves database encryption, and android system permission(access fingerprint for example). Furthermore, our app keeps accessing the database during activity, which will cause a leak.  The solution is to access the database limited time and take a snapshot of data needed.

## Audios
Add audios when the user clicks buttons, leveling up, trophy unlocked, etc.

