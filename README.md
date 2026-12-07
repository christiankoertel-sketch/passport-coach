# Passport Photo Coach (test)

A test web page that coaches someone through taking a New Zealand passport photo in real time: distance, wall gap, head position, expression, lighting and background, then crops the photo to DIA's digital file rules (3:4 JPG, 900-4500 x 1200-6000 px, 250 KB-5 MB).

Everything runs in the phone's browser. Photos are never uploaded.

Pricing: taking and checking a photo is free. The full-size digital file and a 6x4 print sheet (six 35 x 45 mm photos) unlock for NZ$4.99 through a Stripe Payment Link. While the person pays, the finished files wait in the browser's own storage on the phone (IndexedDB) and unlock when Stripe sends them back with `?paid={CHECKOUT_SESSION_ID}`. Payments stay off until `PAY_LINK` in index.html is set. The unlock is checked in the browser only, so a technical person could get the file without paying; a small server check can be added later if that matters. Not a government service; DIA's own online photo checker and a passport officer make the final call.

Uses Google's MediaPipe Face Landmarker (Apache 2.0).
