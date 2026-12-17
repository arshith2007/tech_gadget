TECH GADGET REVIEW & COMPARISON HUB
===================================

HOW TO OPEN
-----------
1. Unzip Tech_Gadget_Review_Comparison_Hub.zip.
2. Open the folder Tech_Gadget_Review_Hub.
3. Double-click index.html (opens in any modern browser).
4. Use the navigation bar on every page. Every page has a Home link.

FILES
-----
10 HTML pages: index, smartphones, laptops, audio, smart-gadgets, compare,
reviews, customer-reviews, shopping-deals, xml-guide
Gadgets.xml  - 23 sample gadgets
Gadgets.xsd  - XML Schema for Gadgets.xml
images/      - one image per product (G001.svg ... G023.svg)

VALIDATE THE XML
----------------
xmllint --noout --schema Gadgets.xsd Gadgets.xml

IMPORTANT NOTES (READ THIS)
---------------------------
* PRICES ARE DEMO VALUES. They are marked "DEMO PRICE" everywhere. No live
  price is ever retrieved, and no page claims one. The "Live Price" field says
  "Price unavailable" because no price API is connected.
* BUY LINKS: every product has a Buy on Amazon.in and a Buy on Flipkart button.
  These open the store's SEARCH results for the product name (not a specific
  product page), because exact product page URLs could not be verified. The
  search boxes in the header also search Amazon.in and Flipkart directly.
  To link directly, replace the href with the exact product URL (or your
  affiliate link) in the HTML and in Gadgets.xml.
* IMAGES: the images in images/ are clearly labelled ILLUSTRATIVE PLACEHOLDER
  drawings, not photographs. Real product photos are copyrighted, and they
  could not be downloaded in the environment where this project was built.
  To use real photos you are licensed to use: save a photo into images/ (for
  example G001.jpg) and change src="images/G001.svg" to src="images/G001.jpg"
  in the HTML (and ImageFile in Gadgets.xml). Photos from Wikimedia Commons
  or the manufacturers' press kits are usual sources; check each licence.
* NO CSS / NO JAVASCRIPT: colours use old HTML presentation attributes (bgcolor,
  font color, table attributes). These work in all browsers but are
  deprecated in HTML5, so an HTML validator will report warnings for them.
* The customer review form is a demonstration; nothing is saved.
* Reviews are editorial summaries from specifications, not hands-on tests.
* Specifications and prices are indicative; confirm on the seller page.

HOW GENUINE LIVE PRICES COULD BE ADDED
--------------------------------------
Static HTML without JavaScript cannot refresh prices itself. You would need
a server-side service using authorised access (the Amazon Associates product
API and the Flipkart Affiliate API, both require approved accounts) that writes
verified prices, seller, discount and timestamp into Gadgets.xml (PriceType
LIVE) and regenerates the pages. Do not scrape shopping sites. API credentials
must be kept on the server, never inside these files:
   AMAZON_ACCESS_KEY  = <your key here>
   AMAZON_SECRET_KEY  = <your secret here>
   AMAZON_PARTNER_TAG = <your associate tag here>
   FLIPKART_AFFILIATE_ID    = <your id here>
   FLIPKART_AFFILIATE_TOKEN = <your token here>
