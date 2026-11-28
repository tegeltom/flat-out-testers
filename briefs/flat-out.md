# Brief: Flat Out Coffee admin app (iPhone)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only what is below changes.

The app runs a small mobile coffee trailer that trades at a country market. It
has two partners and no staff. It is already signed in to a local TEST copy
with made-up data: every sale, client and enquiry is fake, so you can save,
edit and delete freely. There is no sign-up, so skip that part of the rules.

- Tabs: Today, Stock, Scan, Money, More. Use all of them.
- Out of scope: the camera (no camera in the simulator, so a scan that needs
  one is not a bug), anything that opens Safari or another app, and the card
  terminal. Never try to pay or send money. A web page shown inside the app
  (the till, the kitchen screen) is fine to look at, but spend little time there.
- Ignore the e-mail rules: when a form needs an e-mail, use
  `<persona>@example.com`.

What the owners care about most, so check these on every screen you visit:
1. The last item on every scrolling screen must sit clear above the bottom tab
   bar when you scroll right to the end. Anything tucked behind the bar is a
   major issue.
2. A screen whose content fits must not scroll. Scrolling where it isn't
   needed is a minor issue.
3. Every screen should look like the others (dark header with a card over its
   edge, cards on a sand background). A screen that is just a plain list stands
   out: report it as cosmetic, with its name.
4. Back must return to the tab you came from.
5. Numbers must agree between screens (today's sales on Today and on the
   market day screen, a stock count and the shopping list it makes).
6. After you save something, leave the screen, come back and check it stuck.
   Then try to edit it again: not being able to fix a saved entry is major.
