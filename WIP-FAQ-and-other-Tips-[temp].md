# F.A.Q.
## The Leaderboard
### The leaderboard isn't there!
   - Make sure you installed __Both__ LeaderboardCore and Beatleader, available from Modassistant or their respective Github repositories

## Replay System
### Why is my screen black on Desktop?
   - Make sure you have the latest version of Camera 2 available on ModAssistant or from the Github repository

   - If you are taking advange of the "scenes" function in Camera 2, make sure you have at least 1 camera with the replay scene assignment

### How do I hide the UI on desktop?
   - Press H 

   - Open the UI elements menu to toggle specific elements to hide (Seek bar doesn't hide yet)

## PP System
### I got [x] pp from map but my total only went up by [smaller than x] amount!
Map PP and total PP are calculated differently

   - Map PP is an approximate reflection of your performance on the map

   - Total PP is calculated from your TOP plays sorted by map PP using an Accumulation Constant of 96.5%

      - Top play gives 100% Map PP towards your total, 2nd top play gives 96.5%, 3rd top play gives 93.12%. 

        Formula used is Map PP * 0.965^(n-1) 

        For example, say you got 370.2pp on a map and it's your 5th best play: 370.2pp * 0.965^(5-1) = 321.03pp. 321.03pp would be added to your total ONLY if you just started playing.

        However in most cases, your new shiny top play also just de-valued every play under it, making the total pp gained much smaller than you imagined it to be.

        The fastest way to quickly raise your total PP is to consistantly set better and better plays. One top performing play won't do much here


## Extra Features
### Leaderboard
   - Click your profile picture at the top right to show metric toggles


# Tips for getting your map noticed by RT:

   - Map votes are pooled across all difficulties in the Standard Gamemode

      - While having lower difficulties is not a requirement, it certainly helps to push your map towards the top

