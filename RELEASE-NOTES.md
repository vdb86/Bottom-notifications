# Release notes

What changed in each version of [Bottom notifications](https://play.google.com/store/apps/details?id=com.bottomnotifications.app), newest first. The same text as the app's What's new page.

## 3.3.2

- The Action wheel keeps its layout near a screen edge, also when the button is snapped. A ring that does not fit becomes one arc round the button, with its actions in the same order (the icons get a little smaller when there is not enough room), instead of scattering the ones that did not fit. The wheel editor has a new Preview to see the wheel as a button snapped to the bottom edge or in a corner opens it.
- New (Pro): Your own Action wheel layouts for a snapped button. In the wheel editor, set When snapped to My layouts and arrange one layout along an edge and one for a corner, each with its own icon size and spacing (they start as a copy of the automatic arcs). The edge layout is used when the whole half wheel fits next to the button, the corner one otherwise, mirrored on the other edges and corners.
- New (Pro): Clear all actions in the Action wheel editor empties every slot of the wheel at once (after a confirmation). While you edit a snapped layout, it clears only that layout.

## 3.3.1

- New (Pro): Full-screen notifications can show their card at the bottom of the screen (full-screen Look settings, Layout: Card at the bottom).
- New (Pro): Wake the screen (General tab, Lock screen card). A new notification turns the screen on while it is off, except for the apps you pick and the ones Do Not Disturb holds back.
- New (Pro): Wake the screen and Keep the screen off in the Notification manager. A rule can turn the screen on for just the notifications you choose, or keep it dark for some.
- New (Pro): A black background for Screen lighting on the lock screen (General tab, Lock screen card, Lock screen lighting), with its own brightness, how long it stays, and the clock and date placed and sized your way.

## 3.3

- New: Snooze all, Dismiss all and Close all for full-screen notifications. When several are waiting, a row with these buttons shows under Snooze, Dismiss and Close, so you no longer close them one by one. With Pro, switch each one off in the full-screen Buttons settings.
- New (Pro): Your own colours for the shade buttons (Shade tab). Give Clear all, Settings, Release held, Do Not Disturb and Snooze all a background, icon colour and border, all together or each its own. The lock screen can have its own colours too.
- New (Pro): Full-screen buttons can each have their own look: colours, border, text size, bold and side padding. Text can now be as small as 8 sp.
- Full-screen buttons now move to a second line when their names do not fit, instead of being cut off.
- New: Notifications start at the top (Shade tab). The shade opens at its full height and fills from the top down, with its buttons at the bottom. The lock-screen shade can have its own setting.

## 3.2

- New: Media player styles (Shade tab, Media player). The media player was rebuilt: pick Classic, Samsung, Android 16 or HyperOS, each with its own layout, buttons, seek bar and animations. New installs start with the style of the phone's maker; if you already use Bottom notifications, Classic stays until you pick another.
- New (Pro): Design your own media player. Start from any style and choose what each line shows (song, artist, album, next song, app, output, buttons), the order, sizes, colours, fonts, the card and the album art, with a live preview. Rename, duplicate, export and import your styles, and give any app its own style, also by long-pressing the player.
- New (Pro): Looks and animations for your styles: button icon sets, shapes, colours and press effects, play / pause changes, cover and text changes on a new song, tap and playback effects, seek bar drawings and thumbs.
- New: Full-screen notifications show a media notification as its player, in the shade's style or (Pro) a style of their own. The lock-screen shade (Pro) can have its own style too.

## 3.1

- New (Pro): Show extra buttons (Shade tab, Buttons and progress bar). Some apps put buttons inside their own notification design, where they did not show up. Switch it on and they appear on a line of their own under the app's buttons, in the shade, on the lock screen and in widgets.
- New (Pro): Snooze all for grouped notifications (Notification grouping). A group now has Snooze all next to Dismiss all, also in its long-press menu, so its notifications come back later instead of being gone. It uses your snooze times and shows while the snooze button is switched on.
- New (Pro): Full-screen notifications get the shade's styling. Pick the card's colour (or a gradient, or no card), its border and corners, the size, bold and colour of the app name, time, title and text, their alignment and line limits, the large icon's shape, a font of their own, and the buttons' colours, corners, padding and border.
- New (Pro): Snooze or dismiss one notification inside a group (Notification grouping). Switch on Snooze on each line, Dismiss on each line or both, and every line of a group gets its own icon at the end. Protected notifications keep only the snooze icon. The lock screen can have its own setting.
- New: Open without dismissing (Notifications tab, or long-press a notification). For apps like calendars, where a dismissed notification counts as done: tapping one of their notifications opens it without telling the app it was dismissed. Choose per app whether it hides after opening (until the app updates it) or stays.

## 3.0

- New: Time and date (Shade tab). Choose how notification times read: 24 or 12 hours, with or without seconds, a date format, your own pattern, or "5 min ago". And show a clock with the date above the shade, on the lock screen too, in the size and colour you like. Widgets can follow the shade or use their own format.

## 2.9.1

- New (Pro): Animation speed. Make the shade's open and close, the floating button's appear and hide, full-screen notifications, the new-notification animation, the swipe feedback and the Action wheel faster or slower (0.5x to 2x). They now play at the same speed whatever the developer options' animation scale is.

## 2.9

- Per-app button and Edge swipe behaviour: pick apps separately for Hide, Click through, Snap and Unsnap.
- Fixed the floating button creeping away or landing in the wrong place after rotating the phone, also when leaving an app where it snaps or unsnaps.
- New: full-screen notifications. Pick apps, trigger words or a Notification manager rule, and their notifications show full screen when they arrive, with Snooze, Dismiss, Close and their own buttons. One app is free; with Pro, more apps, trigger words, rules, the lock screen and your own look.
- New: choose the font of your notifications from the fonts on your phone (Shade tab), and with Pro a different font for any app.
- New (Pro): Let taps through. A tap on the floating button or an Edge swipe strip can go to the app below while swipes keep working: set it as the Tap action, or only in the apps you pick. Needs the accessibility service (turn it off and on once after the update).

## 2.8

- Several Pro features are now free.
- New: lock the floating button's position, and choose how long to hold it before it moves (Button tab, Position card).
- New with Pro: Screen lighting on the lock screen too (Lock screen card), and any of its settings can be different there. A notification that wakes the screen lights it, and unlocking carries the light on to the home screen.
- The lock-screen button (Pro) now has the floating button's gestures and Action wheel. Actions that open something ask you to unlock first, and any gesture can be different on the lock screen.
- The lock-screen button (Pro) now plays the floating button's appear and hide animation, also each time the screen turns on, and the animation can be different on the lock screen. Unlocking swaps it for the floating button without a blink.
- Fixed the shade's newest notification sometimes sitting below the bottom edge, and the list creeping up by itself after opening or after swiping a notification away.
- The floating button answers a tap at once, also while notifications are arriving and Screen lighting plays. (A tap used to wait a moment in case a second tap followed; two quick taps were lost.)
- Fixed the lock-screen button (Pro) sometimes being invisible after the screen turned on, although it still worked when tapped.

## 2.7

- New with Pro: the floating button on the lock screen too. Tap it to open the shade, drag or fling it to move it. It shares the floating button's position and settings, and any setting can be different on the lock screen. Needs the accessibility service.
- Omnideck actions: with several Decks in Omnideck 3.3 (Pro), choose which Deck an Open or Show / hide Deck action opens. Its name stays up to date when Decks are renumbered in Omnideck.
- Swiping notifications away is easier: new Diagonal swipes and Dismiss cue switches on the Shade tab, and Advanced swipe settings go lower.
- Fixed an empty notification sometimes staying in the shade after dismissing an app's last notification.

## 2.6.1

- Fixed the list widget showing icons and pictures on the wrong notification after dismissing one.
- Fixed the floating button moving to the middle of the screen or off it when folding or unfolding a foldable phone.
- Fixed the floating button hiding behind the navigation buttons when snapped to the bottom of the screen.

## 2.6

- Edge swipe: give each strip its own touch area (position and width), and tap a strip to run an action or open the Action wheel. The Action wheel can also open at a fixed spot instead of where you touch, and has a new Opacity setting.
- New optional buttons below a notification: Copy code, Open link, Call and Email appear when the notification contains one of those. Switch each one on in Buttons below the notification on the Shade tab. The Actions button now finds email addresses too.

## 2.5

- Pinning and protecting are now separate: pin a notification at the top or the bottom of the shade, and protect a notification or a whole app so it can't be swiped away or cleared by Clear all. Small icons on the row show what is pinned or protected, and Notification manager rules can pin, unpin, protect and unprotect.
- Apps pinned to the top now stay at the top of the shade and the list widget when newer notifications are at the top.
- New buttons at the bottom of the shade: Clear all and Settings, plus Release held, Do Not Disturb and Snooze all with Pro. Choose which ones show and their order on the Shade tab.
- Gestures are simpler: each button now has one set of gestures, a tap plus either directional swipes or an Action wheel, edited right on the Button tab. Gesture modes are gone; your default mode's gestures were kept.
- New Edge swipe tab: invisible strips on the screen edges. Swipe in from an edge to open the shade, or give each direction its own action or an Action wheel. "Show floating button" moved to the top of the Button tab.
- New "Hide when the shade opens" switch on the Button tab: the button steps aside while the shade is open. Free for everyone.
- Edge swipe: give each strip its own actions, or let both share one set with Mirror, for directional swipes and the Action wheel. The wheel editor shows the half wheel on its real screen edge.
- Fixed the button sometimes not coming back after unlocking the phone, which could also block taps in the next app.
- The long-press menu on a notification stays inside its panel and shows when there are more options to scroll to.
- New "Omnideck action..." for every gesture, Action wheel slot and Edge swipe: pick any action in Omnideck (an app's screen, a link, a website, a saved text, a web request, a Deck trigger and more), give it a name and an icon, and Omnideck runs it. Needs Omnideck 3.0.
- New Animals page on the General tab: a little pixel-art dog or cat lives at the bottom of your screen. It walks, sniffs, plays and naps, and taps go right through it. The Labrador and the House Cat are free; 15 more dog breeds, 18 more cats, size, energy, when it comes and goes, and a mode where it runs in and barks or meows when a notification arrives come with Pro.
- Uses much less memory while running in the background.

## 2.4

- Added 7 subtler effects around the button: Swell, Fireflies, Raindrops, Wobble, Gyro, Drizzle and Fringe.
- Screen lighting now lights up only for notifications that alert you. Silent, ongoing and progress notifications don't, and the light fades out when its notification goes away.
- Replying from the shade opens the keyboard by itself, and the notification you're replying to stays visible above it.
- Fixed the effect around the button playing below the button on phones with on-screen navigation buttons.
- In the centred browsing modes, a short swipe now moves to the next notification, and notifications settle into place faster.
- Fixed taps on notifications sometimes doing nothing in the centred browsing modes until you scrolled.
- Fixed the shade's media controls stopping working after the player restarted.

## 2.3.1

- Fixed taps near the button not reaching the app below while Screen lighting or the button's appear and hide animation played.

## 2.3

- Added Screen lighting: the screen lights up when a new notification arrives. Pick a screen border effect and an effect around the button, and they play together.
- Added 10 screen border effects and 13 effects around the button that follow its shape, with colour, width, transparency and duration options.
- Added a Screen lighting action to the Notification manager, so a rule can light up in its own style.
- Added the Action wheel: swipe from the button to open a wheel of actions around it, then slide onto one and lift. Each gesture mode can use its own wheel.
- Added Previous app, Assistant, Torch and Toggle mute actions.
- Added animations for the button while media plays, such as Record, Tape and CD, with their own colour.
- The button can now appear and hide with any of the 36 shade animations. Use Try it to see it on the button.
- Added a Text tab to app and custom actions: save texts and paste them with a gesture.
- Added a Test button to Add action's activities and the intent editor. Screens that other apps can't open are now marked.
- Added icon pack support, and your own icon for any app.
- Lists and menus now show when there is more to scroll.
- Add action opens faster, and its tabs no longer get stuck between two pages.
- Menus can no longer be closed by an accidental swipe.
- Clearer messages for backup, restore and update checks.

## 2.2

- Added Material You support.

## 2.1.1

- Fixed a bug for Ferris wheel, Card stack, Coverflow and Origami animations.

## 2.1

- Added translations for multiple languages. If something reads wrong in your language, please report it.
- Added album art background settings for the button.

## 2.0.4

- Added an update checker.
- Added a changelog.
- Improved a couple of pages for smaller phones.

## 2.0.3

- Improved the notification icon cluster on Xiaomi phones.
- Added the ability to hide the ongoing "displaying over other apps" notification.
- Added more actions for the Omnideck connection.
- Added an option to change the distance between notifications.

## 2.0.2

- Fixed a bug with grouped notifications.
- Added the option to choose which side of the screen the shade opens on, when its width is not set to 100%.

## 2.0.1

- Added 10 more Notification manager templates.
- Small fixes and improvements.

## 2.0

Major release!!!

- Added the Notification manager: set rules that watch for notifications and then perform actions for you.
- Added snooze and action buttons: choose how long a notification is snoozed, and open, copy or share a code, a link, a number or the message.
- Long press a row for a menu: pin, group, exclude, or make a rule.
- Added notification grouping: group the notifications from the apps you choose.
- Fixed a bug where the notification shade overlapped the on-screen navigation buttons.

## 1.9

- Implemented 8 directional swipes for the button.
- Implemented short and long swipes.
- Implemented the 8 directional configurator.
- Improved the action picker.

## 1.8

- Added new shade animations.
- Small fixes and improvements.

## 1.7

- Added more notification browsing animations.
- Added 70+ themes.
- Additional improvements and fixes.

## 1.6

- Further attempts at improving widget performance.
- Added fixes for foldables.
- Added 50+ icon animations for the button.
- If you own Omnideck, you can now assign a gesture action that shows Omnideck's popup.

## 1.5

- Fixed a bug where the widget close button size did not change.
- Added more debug capabilities.
- Added fixes for stale widget data, which could mix up notifications in widgets.

## 1.4

- Fixed a bug where a non-Pro user could switch gesture modes accidentally, with no obvious way back to the default gestures.

## 1.3

- Updated target API requirements per a Google Play notification.
- Added advanced swipe settings for notifications (swipe distance and speed).

## 1.2.4

- Initial release.
