# Conspiracies UI prototype
Enable **Vanilla Murders and Intrigue Expanded** in the launcher and restart CK3. Test in a disposable save with no other HUD mod enabled.

1. Open the administrative icon immediately below Factions. It should show **Conspiracies** and an empty state.
2. Click **Create Conspiracy** in the sidebar or Decisions. The decision preview shows pink TODO placeholders. Close it to leave the roster empty, or select **Free Prisoner** and confirm to open the founding event. Choose one starting position. The panel should show only that card alongside the leader. To set the captive, right-click any imprisoned character, then choose **Set as Conspiracy Captive**. You can replace the captive the same way.
3. Click the blank portrait on the role you want to fill. Select an eligible adult courtier in the appointment panel beside Conspiracies and confirm. This is not a Decisions screen. Closing the picker should leave the seat empty. Test filling Siege Commander before the other roles; only that role should change. A deceased recruit leaves that role open for replacement.
4. Close and reopen the panel and save/reload: the conspiracy and assignments should remain. Disband and verify the empty state returns.
5. If a control fails, check the fresh CK3 error.log and gui_warnings.log for "ve_intrigue".

The panel uses the same right-hand frame as Military, Intrigue, and Council. The gui/hud_sidebars.gui override only makes the native right-hand background also appear for Conspiracies. The full gui/hud.gui is an intentional override to insert one button in the vanilla stack; merge that insertion and the marked panel when rebasing onto new vanilla HUDs or another mod that changes the HUD. The launcher-level descriptor outside the repo already points to this folder.

Tab-switch test: open Military, then Conspiracies, then Council. Each should replace the last. Also try the Intrigue keyboard shortcut while Conspiracies is open. The founding decision preview temporarily covers the roster and returns to it when dismissed.

## AI prison breaks

On imprisonment, each eligible AI spouse, close relative, friend, best friend, lover, soulmate or ally gets one immediate roll until a rescue launches. Overlapping relationships give no extra rolls. The base chance is 5%. Loyal and Compassionate each add 5 percentage points, Brave and Schemer each add 3, and Family First (Patriarch or Matriarch) adds 10 for spouses and close family only. The total caps at 30%. A successful roll still requires a recruitable insider. A missed roll or failed recruitment leaves the yearly fallback available.

Once a year, adult landed AI rulers on the playable pulse can try to free a spouse, then close family, if their opinion is at least zero. The captor must be in diplomatic range. An existing active rescue takes priority. The ruler prefers willing AI insiders, ranks them by Intrigue and can spend a usable hook after the scheme starts. A launch sets a three-year cooldown. Autonomous siege wars and standalone perk schemes remain disabled.

In a disposable save, imprison a liked spouse at a nearby foreign court. Give the spouse a close relative at that court who likes the rescuing ruler. After the ruler's yearly pulse, check for vcce_ai_rescue on the head and a prison break owned by the insider against the captor. Release the spouse and verify both clear. Repeat with no eligible courtiers and verify no active conspiracy or cooldown remains. Test a reluctant courtier with a usable hook and verify the hook is used only on launch.

## Conspiracy notifications

Send each outcome once to every directly affected player, including the conspiracy head, participants, the prisoner and the player holding that prisoner. Use the captor at resolution where available and retain the last known captor for death or release. Route new Free Prisoner endings through vcce_notify_rescue_result before clearing the roster. Do not announce AI recruitment checks that never launched a conspiracy.

Outcome reports use the acknowledgment letter vcce_outcome.0001. Test as the captor, prisoner and conspiracy head. Verify a single letter per affected player, no duplicate toast and no letter for an unrelated ruler. Standalone prison breaks still use interface messages.
