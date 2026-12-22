# Secret Santa

A Christmas gift exchange you can run from one web page. Hang stockings by the fire, draw the names, and let everyone open a present to see who they're giving to. With music-box carols.

- **App:** https://manny-18.github.io/secret-santa/
- **Four-phone demo:** https://manny-18.github.io/secret-santa/demo/

## How to run a group

**Host**
1. Open https://manny-18.github.io/secret-santa/#host, then set your name, group size, budget, date and a host code. Keep the host code: it can't be recovered.
2. Send the invite to your friends. It's one link for everyone, and their stockings appear on your screen by themselves.
3. When everyone is in, the names draw themselves. You can also draw sooner from **Host tools**.

**Friends** open the invite, then pick a name and password and write a short bio. After the draw, the same page shows their present.

## Good to know

- Groups are stored in a Firebase Realtime Database. A group can be read and changed by anyone who has its invite link, so share the link only with the group.
- Who drew whom is encrypted twice: once for each person's password, and once for the host code. Names and bios aren't encrypted.
- With the host code, the host can see who has whom, change anyone's match and reset anyone's password. Passwords themselves are never stored.
- A private link holds the name in scrambled form, not strongly encrypted. Anyone who has the link can open it.
- The music is *Jingle Bells*, *Deck the Halls* and *We Wish You a Merry Christmas*, played by the browser. It plays on arrival if the browser allows it. Most browsers block sound until a tap, so visitors see a front door first and the music starts when they open it. The music button turns it off, and that lasts until the tab is closed.

## Files

- `index.html`: the whole app, with no build step. The database address is the `SHARED` line; empty it to run without a database.
- `database.rules.json`: the access rules for the database
- `demo/`: four phones sharing one pretend group
