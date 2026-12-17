# Tide & Tackle: App Store checklist

The game code is ready for ads and ruby purchases. What's left is App Store
setup, a privacy policy, the store listing, and testing on the Mac. Work top to
bottom.

*Last checked against the code at V0.9.9.9.9.4 on Dec 16, 2026.*

## Already done in the game

- **Retry after a lost fight.** Legendaries, tournament fish, surf and ice fish
  offer one retry: watch an ad, or pay 5 rubies. Ultra legendaries stay free.
  Short on rubies, the pay button opens the ruby store.
- **Ruby store.** Tap the ruby counter, or Shop → Special → Get Rubies.

  | Product id | Rubies | Price |
  |---|---|---|
  | `rubies_100` | 100 | $0.99 |
  | `rubies_550` | 550 | $4.99 |
  | `rubies_1200` | 1,200 | $9.99 |
  | `rubies_2600` | 2,600 | $19.99 |
  | `rubies_7000` | 7,000 | $49.99 |

- **Website vs app.** On the website the ad button is hidden and the store says
  to get the app. Purchases only happen inside the app, through Apple, as Apple
  requires.
- **Local test mode.** On `localhost` / `127.0.0.1` the ad and purchases are
  simulated, so you can play the whole flow without paying.
- **Account deletion** is already in Settings (Apple requires it).
- **Tracking and ad consent.** The app asks Apple's tracking question and shows
  Google's consent form before loading ads.
- **Sign in with Apple isn't needed.** Accounts use username/email and
  password only, with no Google or Facebook login.
- **Player safety (Apple guideline 1.2).** Usernames, lobby names, home signs,
  pet names and chat are filtered for offensive words. Players can report
  (by email to the support address) and block other players.
- **Friends-only chat.** Chat works only between friends: in your home or a
  friend's, co-op worlds, and online pool and chess. It's off in public
  lobbies, online matches, Battle Royale and Gone Fishin, and guests can't chat.
- **Nine languages.** English, Spanish, Portuguese, French, German, Italian,
  Japanese, Chinese and Korean. Players pick one when they create an account
  or in Settings.

## 1. Accounts

- [x] **Apple Developer Program**: $99/year. Enrollment is active, since the app
  record and the team ID (`2Y6R8447KG`) in Xcode both exist. Renew yearly or
  the app comes off the store.
- [x] **AdMob** (Google's ad network): free. admob.google.com
  - iOS app and Rewarded unit created on Nov 30, 2026.
    - App ID: `ca-app-pub-5965361676717130~3621280187`
    - Rewarded unit ID: `ca-app-pub-5965361676717130/3507931240`
  - The AdMob app isn't linked to the App Store listing yet. Link it in AdMob after launch.
- [x] **RevenueCat** (checks Apple purchases and keeps the records): free until
  $2,500/month in revenue. revenuecat.com
  - Project created with an App Store app for bundle ID `com.chainblaino.tidetackle`.
  - The In-App Purchase key was uploaded.

## 2. Set up the Mac

- [x] Xcode, Node.js and the game are on the Mac. The `ios/` project is built
  and committed from there.
- [ ] Before each build, update Xcode if the App Store offers it. Apple only
  accepts uploads built with a current Xcode.

## 3. App Store Connect

- [x] Create the app record: **Tide & Tackle: Fishing Game**, bundle ID
  `com.chainblaino.tidetackle`, SKU `tidetackle001`. The Capacitor `appId`
  matches.
- [x] Sign the **Paid Apps agreement** and fill in your banking and tax info
  (Business section). The EU (DSA trader status) is skipped for now.
- [x] Create the five products above as **Consumable** in-app purchases, with
  the exact product ids. Each has a display name, a price and the review
  screenshot `ruby_store_review.png` (kept out of git).
- [x] In **RevenueCat**, add the five products. No offering is needed: the game
  loads the products by id. The In-App Purchase key (`K28K8Q38CR`) is uploaded.
- [ ] Optional: an **App Store Connect API** key in RevenueCat, so its product
  status stops saying "Could not check". Needs API access requested first.

## 4. Email security fix (you deploy it, not Claude)

The code that keeps player emails out of public profiles is on `main`, but it
does nothing until the new rules are live.

- [x] Deploy the rules (published from the Firebase console, Dec 11).
- [x] Username rule: the database only accepts usernames of 3 to 16 letters,
  numbers and underscores (published from the Firebase console).
- [x] Run the email migration (`tools/strip-public-emails.js`). The dry run on
  Dec 11 found nothing left to change: 21 usernames and 19 users already clean.
- [ ] Test login, sign-up and friends on the simulator afterwards. Claude can
  help with this part.
- [ ] Test the new online features with two signed-in accounts that are
  friends: chat in a home, an online game of chess, and Battle Royale Duos.
  They were only tested in the preview against a stand-in for the database.

## 5. Release config

In `index.html`, search for `TT_CONFIG`:

- [x] `admobRewarded.ios`: set to the live unit
  `ca-app-pub-5965361676717130/3507931240`.
- [x] `revenueCatKey.ios`: set to `appl_dsThqqhiuxebNBGnBxkzYCeJcUi`.
- [ ] `admobTesting`: still `true`. Set it to `false` for the build you submit.
  Keep it `true` while you test, or tapping your own live ads can get the AdMob
  account suspended.

## 6. The iPhone app (Capacitor)

- [x] Capacitor project, `appId` `com.chainblaino.tidetackle`, game in `www/`.
- [x] Plugins: `@capacitor-community/admob` and `@revenuecat/purchases-capacitor`.
- [x] `Info.plist`: `GADApplicationIdentifier`,
  `NSUserTrackingUsageDescription`, and AdMob's 50 `SKAdNetworkItems`.
- [x] App icon (plus the tinted version) and launch screen.
- [x] **iPhone and iPad** (decided Dec 11). The project supports iPad
  (`TARGETED_DEVICE_FAMILY = "1,2"`). That means iPad screenshots and Apple
  testing it on an iPad. To skip both, set the target's Supported Destinations to
  iPhone only in Xcode.
- [ ] **Testing on the Mac:**
  - [ ] `git pull`, then `npx cap sync ios`.
  - [ ] Run it in the simulator, then on your own iPhone.
  - [ ] Buy rubies with a **Sandbox** tester account. Create it in App Store
    Connect → Users and Access → Sandbox.
  - [ ] Watch a test ad from the retry screen.
  - [ ] Switch the language in Settings and check a few screens.

## 7. Store listing

- [x] **Privacy policy URL:**
  `https://chainblaino.github.io/tide-tackle/privacy.html`, contact
  `tideandtacklefishing@gmail.com`. Updated Dec 16, 2026. It covers:
  - Firebase accounts: username and email
  - saved game progress, friends and multiplayer, including online pool
    and chess moves
  - friends-only chat: what's stored (the 40 newest messages per place), who
    sees it, filtering, reporting and blocking
  - AdMob advertising data and tracking
  - purchases (handled by Apple and RevenueCat)
  - Google Fonts (the player's IP address reaches Google's font servers)
  - how to delete your account
- [ ] **App Privacy form** in App Store Connect. Declare the same data: email,
  user ID, identifiers and usage data for ads (used for tracking), purchase
  history, gameplay content, and chat messages as **Other User Content**
  (linked to the player, not used for tracking).
- [ ] **Age rating questionnaire:**
  - Cartoon or fantasy violence: Infrequent/Mild (boss fights, snowballs,
    cannons).
  - In-app purchases: yes.
  - No gambling, and nothing random is sold for real money.
  - Messaging/chat: yes. Chat is friends-only, but it probably still counts as
    messaging, which likely raises the rating above 9+ (perhaps 13+). The
    questionnaire shows the rating as you answer, so check it there. If the
    rating matters more than chat, chat can be hidden for launch with one
    setting and turned back on in an update.
- [ ] **Screenshots:**
  - iPhone 6.9" (required; Apple scales it down for smaller phones).
  - iPad 13", only if you keep iPad support.
- [ ] **Description, keywords, support URL and contact email.**
- [ ] Optional: add the eight other languages to the listing (App Store
  Connect → App Information → Localizable Information), so players in those
  countries find the game more easily.
- [ ] **A test account for Apple's reviewer**, with its login in the review notes.
  Mention that ads and purchases are in the retry screen and the ruby store.

## 8. Upload and submit

- [ ] Set `admobTesting` to `false` and bump the build number. Every upload
  needs a higher build number than the last; it's 1.0 (1) now.
- [ ] In Xcode, pick **Any iOS Device**, then Product → Archive → Distribute App
  → App Store Connect.
- [ ] Play the build through **TestFlight** once, including a sandbox purchase.
- [ ] In App Store Connect, attach the build and the in-app purchases to version
  1.0, then **Submit for Review**. Review usually takes a day or two.

## Things to know

- **Copyright risk.** Apple can reject an app whose art copies existing
  characters (guideline 5.2.1). The Dec 2026 review fixed everything it found:
  - new art for Net Guy, Mia, Wendy and Stella
  - the Jeremy Set became the Legend Set, with a khaki shirt
  - Brody became Woods (#15), Marley became Kai, and Patrick Caldwell became
    Caldwell
  - the bosses aren't based on real people

  The Pirate set wasn't redrawn; take one last look at it before you submit.
- **The name "Tide & Tackle".** No US trademark is registered for it, but two
  small fishing games on itch.io use the same name. Registering it yourself
  (classes 9 and 41, about $350 each) is worth considering, ideally after a
  short talk with a trademark lawyer.
- **Rubies live in the player's save.** A guest's rubies stay on that device
  only, and the store tells guests to sign in to keep them. A determined cheater
  could still edit their save. The fix is to have RevenueCat notify a Firebase
  Cloud Function that adds the rubies on the server. That needs Firebase's
  pay-as-you-go plan. It's worth doing later, but launch doesn't need it.
- **Ads in a tournament.** Watching an ad mid-tournament uses up match time.
  That's the player's choice to make.
- **Updates after launch.** Code changes need a new build, upload and review.
  The website version still updates as soon as you push to `main`.
- **Google Play later.** The game code already supports Android, so adding it
  later is store setup and an Android build, not a rewrite.
