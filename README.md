# Horizontal Tank Converter

Daily stock report for horizontal tanks, in tonnes (bitumen) and litres (LFO, diesel). Kajang MP has 13 tanks: 6 bitumen, 5 LFO and 2 diesel. Rawang has 6: 3 bitumen, 2 LFO and 1 diesel.

It is one file, `index.html`, with no build step, served with GitHub Pages.

The site opens on a plant picker: swipe between Kajang MP, Rawang and LCCT. Kajang MP and Rawang open their calculators; LCCT is under development.

## Kajang MP

1. Fill in the levels in one of two ways:
   - Tap **Scan Slip** and take or choose a photo of the printed slip. A small digit reader inside the page reads the levels on the device; the photo is not sent anywhere.
   - Tap **Paste Levels** and paste the worker's message (`BIT T1 = 4.5`, `LFO T1 = 27`, `Diesel T1 = 120`). Bitumen is in feet, LFO and diesel in cm, and 0 means empty.
2. Tanks marked **Check** were hard to read. Tap one to see the handwriting and correct the level.
3. Say which bitumen is in each tank: 60/70, PG76, PG76FS, CRMA or a custom name. Tank 1 starts as PG76 and the others as 60/70. The device remembers changes; levels start empty on every visit.
4. Tap **Copy Report** and paste the dated summary into a chat, or tap **Share Slip** to send the stock slip as a picture through the phone's share menu (WhatsApp and other apps). On a computer that cannot share pictures the button saves the picture instead.

The stock slip picture adds up bitumen by type and shows how full each tank is. 100% is the whole tank to the top.

A bitumen level written without its point is understood (45 = 4.5 ft). Every amount is copied from the plant's own conversion tables: bitumen at every 1/4 ft up to 8 ft, LFO and diesel at every 1 cm. A level with no line in the table is marked for checking instead of being estimated.

### Filler silo

The **Filler silo** tab turns the depth from the hatch into tonnes for the four Kajang MP silos (P3A - F1, P3A - F2, P3 - F2, P3 - F3) or a custom size, in feet and inches or metres.

1. Choose the silo and the filler type. The bulk density of the filler is shown underneath; **Custom** asks for one.
2. Type the depth from the hatch down to the filler.

The tonnes, volume and filler height are worked out from the silo's size, and the depth table can be copied into Excel. Filler is not part of the stock report. Rawang and LCCT have no silo tab yet, because their silos have other sizes.

## Rawang

1. Copy the worker's WhatsApp message (`B1-114`, `R1-224`, `D-152`), tap **Paste message** and check the preview.
2. Tap **Fill the tanks**, then **Copy report**.

B is bitumen, R is LFO and D is diesel, all in cm. Bitumen is measured from the top hatch down to the surface, so a small number is a nearly full tank; 0 means the tank is empty. 5 MT is taken off every bitumen amount, and nothing left is NIL. LFO and diesel are the wet part of the stick. Anything beside a tank that is not understood leaves that tank blank and marked **Check**; a level is never guessed.
