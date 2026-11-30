# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## This site
An online store in India that sells products imported from the USA. Shoppers arrive
on a phone, mostly from Google or an ad, often straight on a product page. Prices are in INR.

## Hard limits on this site (it is live, real people answer)
- Never pay, never place an order, never choose a payment method. Stop at the first
  checkout step that asks for a phone number, e-mail, address or payment, take the
  screenshot, and report how easy it was to get there.
- Never type a phone number or an e-mail anywhere, and never ask for an OTP. This
  overrides the e-mail rule above: no sign-up, no login.
- Never submit a form (contact, inquiry, review, newsletter, price match).
- Never open WhatsApp, phone or e-mail links. Report that they exist and where they point.
- Adding to the cart, changing quantity, searching, filtering and checking a pincode
  for delivery (use 400001) are fine.

## What to check (product pages are the focus of this run)
You arrive on a product page, as if you tapped a Google result or an ad.
1. Above the fold, without scrolling: can you tell what the product is, the full price in
   rupees, the discount, when it arrives, and whether it is genuine/imported? Note anything
   that is missing, cut off or confusing.
2. Scroll the whole page once: images and zoom, size/variant picker (if any), description,
   pincode delivery check (use 400001), returns line, reviews, "frequently bought together",
   sticky buy bar. Report anything broken, slow, hidden by the keyboard or covered by the
   WhatsApp button.
3. Add to cart, change the quantity to 2, open the cart, start checkout. Stop at the first
   checkout step that asks for phone, e-mail, address or payment (screenshot it).
4. Go back, search for a second product that fits your persona, open it from the results,
   and repeat steps 1-2 more quickly. Compare the two pages.
5. The persona's goal (personas.json, `goal`) where it fits.
6. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
7. Error and empty states: no network answer, empty lists, wrong input.
8. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
