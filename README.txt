AFC CUSTOMER WEBSITE — CUSTOMER FRONTEND PACKAGE

Upload the customer pages/assets in this folder to the ROOT of the connected public GitHub repository, replacing matching customer files. Do NOT upload admin.html; the owner/admin panel must remain in its separate private project/repository.

Included: individual customer pages, saved AFC menu data, cart, active coupon loading from Supabase, full-width animated coupon ticker, large auto-rotating/swipeable dish showcase with dots, animated menu-card image effects, delivery map picker (OpenStreetMap with reverse-geocoded address and coordinates included in delivery_address), and installable PWA files.

Important setup limits: (1) Phone OTP is not active because no OTP/SMS provider is connected. (2) UPI selection is not payment verification; automatic payment confirmation requires a payment gateway account plus secure server-side webhook. (3) Existing order submission uses the current Supabase orders/order_items column names in app.js; verify against the live database before accepting public orders. (4) Map selection uses OpenStreetMap/Nominatim public services and requires internet access.

Food images are illustrative stock photos and can be replaced with AFC's own photos. PWA installation is offered by supported browsers; it is not silently installed and is not a Play Store app.
