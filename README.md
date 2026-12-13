# Kozmikus Kiabálda

A cooperative "shout the instructions" party game for 2–8 phones in one room. All game text is in Hungarian. The whole game is `index.html`, with no build step.

## How it connects

Phones connect through a Google Firebase Realtime Database, so any Wi-Fi or mobile data works. One phone (the "captain", who creates the room) runs the game logic in its browser and must stay on the game screen.

## One-time setup

1. **Firebase:** at console.firebase.google.com, create a project. Then go to Build → Realtime Database → Create Database and choose test mode.
2. **Rules:** on the Rules tab, replace the rules with the following and publish them (test-mode rules expire after 30 days):
   ```json
   {"rules":{"kk":{"$room":{".read":true,".write":true}}}}
   ```
3. **Database address:** copy the address shown at the top of the Data tab (it ends in `firebasedatabase.app`). Either paste it into `DEFAULT_DB` near the top of the script in `index.html`, or enter it on the first launch. The invite link carries it to the other players.
4. **Hosting:** serve the file over HTTPS, for example with GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`). On the free GitHub plan, Pages needs the repository to be public.

## Playing

The captain taps "Új szoba" and shares the 4-letter code or the link. Everyone else opens the same page, enters the code and joins. The captain then taps "Indulás!".
