KAZAKH COMPASS WEBSITE: IMAGE FILES
===================================

To swap any image, replace the file with a new one of the SAME NAME (JPG, under
~400 KB). If the new photo shows something different, also update its description
(alt text) in index.html, in English and in the Russian list near the bottom.

brand/  (final, from the logo pack)
  logo.svg                     Symbol on its forest tile, used in the header at 40x40 px.
  logo-horizontal-on-dark.svg  Full logo used in the footer.
  logo-horizontal.svg          Full logo for light backgrounds (not used on the page yet).
  favicon.svg                  Browser tab icon (../favicon.ico is the fallback for older browsers).
  apple-touch-icon.png         Home-screen icon for phones, 180x180 px.

hero/  (your photo)
  hero-almaty-mountains.jpg        2000 px wide, for large screens.
  hero-almaty-mountains-1280.jpg   1280 px wide, for phones. Replace both together.

tours/
  two-day-canyons-lakes.jpg          your photo (group with the flag at Kaindy Lake)
  one-day-canyons-lakes.jpg          your photo (Charyn Canyon)
  big-almaty-lake-alma-arasan.jpg    your photo (group with the flag at Big Almaty Lake)
  issyk-lake-bear-waterfall.jpg      your photo (group with the flag at Issyk Lake)
  custom-tours.jpg                   your photo (couple above Big Almaty Lake)
  almaty-city-tour.jpg               your photo (Kazakh lunch in wooden bowls)

gallery/  (your photos, shown in a swipeable slider; photos with guests come first;
           clicking a photo opens it large, with arrows to move between photos)
  kaindy-lake-group, big-almaty-lake-group, issyk-lake-group, big-almaty-lake-winter-group,
  issyk-lake-tour-group, black-canyon-swing, big-almaty-lake-couple, kolsai-lake-boating,
  kazakh-lunch-almaty, charyn-canyon-winter, big-almaty-lake-summer, kaindy-lake-winter,
  kolsai-lake-winter-view, charyn-canyon, big-almaty-lake-winter, kaindy-lake-summer,
  snowy-peaks, kolsai-lake-winter, big-almaty-lake, shymbulak-skiing   (all .jpg, 20 photos)
  To add a photo, copy a <figure class="slide"> block in index.html (instructions are in the comment above it).

transport/  (your photos, in the "How we travel" section after the vehicle table; web-sized copies)
  nissan-suv-snowy-hills, nissan-suv-mountain-road, nissan-suv-dry-hills (wide), suv-night-lights,
  toyota-sequoia-valley, toyota-sequoia-roof-rack, toyota-sequoia-mountain-road,
  toyota-suv-autumn-mountains, toyota-suv-roof-box, toyota-hiace (wide), toyota-hiace-inside,
  toyota-hiace-seats, mercedes-sprinter, mercedes-sprinter-inside   (all .jpg, 14 photos)
  Photos fill frames of one shared height; "wide" ones span two columns. Keep exactly two wide photos
  so the rows come out even (4 per row on larger screens, 2 on phones).
  Another tour company's logo was removed from three Nissan photos (web copies only): cropped off the
  right edge of nissan-suv-dry-hills; painted over with the door colour on nissan-suv-snowy-hills and
  nissan-suv-mountain-road. The owner's original photos are unchanged.

social/  (final, from the logo pack)
  og-image.jpg           The branded preview card shown when the site is shared (1200x630 px).

SETTINGS (top of the <script> near the end of index.html, under "OWNER SETTINGS")
  whatsappNumber     +7 705 805 4367 (shown in the booking section; links use the digits).
  maxGroupSize       16 (the price tables on the tour cards go up to this many people).
  routeMapEmbedUrl   Optional embed link for an interactive route map. Empty = the built-in diagram.

PRICES (just below OWNER SETTINGS in index.html)
  Whole-group prices in US dollars, one list per tour: [from, to, price] for each group size.
  Each tour card shows the price for 1 person and, under it, a compact table of prices for 2-16
  people (one row per group size). Change a number in PRICES and the cards and tables update.
  Instead of a number: 'custom' = price agreed on WhatsApp (Two-Day Canyons & Lakes above
  10 people); 'pending' = shows "Price pending" (not used at the moment).
  A group size with no price at all shows "Contact us on WhatsApp" (Issyk Lake, 15-16 people).

All photos were resized for the web, and their camera and location data was removed.
