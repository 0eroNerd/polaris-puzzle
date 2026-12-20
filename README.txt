POLARIS PUZZLE - putting it online for free (GitHub Pages, account 0eroNerd)

1. On github.com (signed in as 0eroNerd) click "+" -> "New repository". Name it: polaris-puzzle. Public. Create.
2. Click "uploading an existing file". Unzip polaris-puzzle.zip, open the polaris-puzzle folder,
   select EVERYTHING inside it (index.html, privacy.html, manifest.json, sw.js, README.txt, games and icons folders)
   and drag it into the browser. Click "Commit changes".
3. Settings -> Pages -> Branch "main", "/ (root)" -> Save.
4. In 1-2 minutes it is live at: https://0eronerd.github.io/polaris-puzzle/

Google Play (later): pwabuilder.com -> paste the link -> Package for stores -> Android.
Use a NEW package id, e.g. com.polarisvirtualsolutions.polarispuzzle, and keep its signing key safe (never in GitHub).
Add its SHA-256 fingerprints to .well-known/assetlinks.json in the 0eroNerd.github.io repo.
Content rating: no violence; cartoon characters; target audience 13+ (NOT a kids/Families app).

Ads and the $4.99 ad-free purchase: games/fizzworks.html has a PolarisMoney block at the top of the scripts.
It is switched off (enabled: false). Update privacy.html and the Play data safety form BEFORE turning it on.

Test panel: tap "Polaris Puzzle" above the Fizzworks title 5 times fast, or open fizzworks.html#admin,
or long-press the level name during a level. Jump to any level, +1000 coins, unlock all, infinite crates, reset.

Adding a game: put it in games/, add a card in index.html, add the file to FILES in sw.js and bump VERSION.
