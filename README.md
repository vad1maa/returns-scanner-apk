# Returns Scanner (Android)

**Download the latest APK (permanent link):** [returns-scanner.apk](https://github.com/vad1maa/returns-scanner-apk/releases/latest/download/returns-scanner.apk)

Current version: 0.1.2. Earlier versions are on the [releases page](https://github.com/vad1maa/returns-scanner-apk/releases).

(open it on an Android phone and allow "install unknown apps" for your browser or file manager when asked; the build is debug-signed).


An internal test release, **not an official PULPO app and not for end users**. It signs in with your own PULPO account and makes
real bookings, so please use it carefully.

Screenshots show sample data from a test system.

## What it does
You scan the return position, then scan the returned items. All items are booked as **rejected** into that position.
The app then creates movement tasks that put the items into a zone you choose, grouped by row and aisle.

## 1. Sign in
Choose the region (EU, EU-SHOW or AM) and sign in with your PULPO username and password.

<img src="screenshots/1-login.jpg" width="260" alt="Login screen">

## 2. Set up
- Choose the **warehouse**.
- Choose the **merchant**. It is never preselected, so check it.
- Check the **supplier** (the first one in the list is preselected).
- Choose the **zone** the returns should go into.
- Pick the **return position** from the list, or scan it, then press **Start**. The list shows only return-type positions of the
  warehouse, with their stock; positions with stock come first.

<img src="screenshots/2-setup.jpg" width="260" alt="Setup screen with the list of return positions">

## 3. Scan the items
- Each scan adds 1. Use **+** and **−** to correct a quantity. To type a barcode, tap "Type a code with the keyboard".
- Each item shows where it goes: **Now** is the position that holds it in the zone, **Last** is its last position from the stock
  history (with the date), and "No history in this zone" means it will stay in the return position.
- If a product has several positions in the zone, choose one in the dropdown on its card.
- If several products share the scanned barcode, the app lists them with name, SKU, article number and stock. Tap the one you
  are holding, or cancel. It asks on every scan of that barcode, and other scans don't count while the list is open.

<img src="screenshots/3-scan.jpg" width="260" alt="Scan screen">

<img src="screenshots/6-shared-barcode.jpg" width="260" alt="Choosing between products that share a barcode">

## 4. Review
Press **Done, review tasks**. The app lists the tasks it will create (one per row and aisle) and the items that stay behind.

<img src="screenshots/4-review.jpg" width="260" alt="Review screen">

## 5. Create
Press **Book receipt and create tasks**. The app books one incoming-goods receipt (IG-…) with all items rejected in the return
position, then creates the movement tasks (RE-…) from that position.

<img src="screenshots/5-done.jpg" width="260" alt="Done screen">

## Please be careful
- This is not an official PULPO app. The app has no undo. If something was booked wrongly, fix it in PULPO.
- Do a small test first, ideally on EU-SHOW, and check the receipt and the tasks in PULPO.
- The scanner must type the code into the field and press **Enter**.
- Products managed by lot or serial number are blocked.
- Scans are saved on the phone. If the app is closed in the middle of a return, press **Resume** on the setup screen.
- If a message says PULPO did not answer clearly, look in PULPO before pressing anything again, so nothing is booked twice.
