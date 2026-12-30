---
name: mekrix
description: Get a design made and delivered as a physical object. Use when the user wants a gadget or product they designed built, something 3D printed, laser cut, CNC machined, cast or injection moulded, a PCB fabricated or assembled, a book, brochure, manual, poster, framed print, mug, t-shirt, hoodie, cap, tote bag, bottle, notebook or patch printed or embroidered, stickers, keychains, enamel pins, badges, patches, lanyards or challenge coins, business cards, flyers, postcards, menus, invitations, calendars, labels, a banner, a shop sign, a trade show stand, printed boxes, bags or pouches made, a letter or postcard sent by post in the US, or several of these in one order. Also use when they ask what it would cost to make something, or how to get it manufactured. File checks, quotes, orders and tracking through the Mekrix MCP server or REST API.
---

# Making things physical with Mekrix

Server: `https://mekrix.com/mcp` (OAuth or `Authorization: Bearer pb_sandbox_…`).
No key yet? Use `/mcp/public` → `sandbox_signup`, or `POST /api/v1/sandbox/signup`. For a rough price without a key: `estimate_price`, or `GET /api/v1/estimate?process=pcb&dimensions_mm=80x50x1.6&quantity=5&country=US`.
What to send for each kind of thing, and its limits: `https://mekrix.com/make.md`. Sandbox orders are simulated: say so to the human.

## Workflow (always in this order)
1. **Design file.** Export the right format: STL/3MF for 3D printing, DXF/SVG (mm, text as outlines) for laser
   cutting, STEP for CNC, a flat Gerber ZIP (+ BOM/CPL CSVs for assembly) for PCBs, PDF with 3 mm bleed for
   books and packaging, PNG/JPG at ≥150 DPI (ideally 300) for prints and merch. For a finished electronic product: one ZIP with
   Gerbers, `bom.csv`, `cpl.csv`, the case (STEP or STL) and short assembly, firmware and test notes. Letters: a PDF of up to 10 pages,
   and `return_address`, the sender's real address in the US. Read the letter back to the human before you order.
   Merch: `list_capabilities` with `product` (`hoodie`, `cap`, `water_bottle`, `notebook`, `patch`…) lists the sizes and colours; put one of each in `size` and `color`.
   50 stickers or more: also quote `round_sticker`, `square_sticker` or `die_cut_sticker` (50x50mm or 80x80mm): often half the price of `sticker` at 3x3in.
   Keychains, charms, pins and magnets are cut around the picture: send a PNG with a transparent background and the longest side in `size` (`50mm`).
   Business cards, flyers and leaflets: one PDF for each design, page 1 the front and page 2 the back, 3 mm bleed.
2. **upload_file** (public HTTPS url, or base64 for files under ~1 MB) → `file_id` + analysis.
3. **validate_design** → apply every `suggested_fix`, re-export, re-upload, re-validate until `pass: true`.
4. **get_quote** with all items in one manifest (mixed domains are fine: one order,
   one payment). Each part ships from its own supplier, and things from the same supplier are ordered together
   (`ordered_with`), so put all ten photos in one order: ten orders would pay for ten deliveries. Things for several people: one item each, with their address in `deliver_to` (up to 25), and read every address back. The human wants one parcel? Set `optimize` to `fewest_parcels`: one supplier then makes as much of it as it can (a board and its case, for example). Packing parts from several suppliers into one box takes a `kitting` line. It works in the sandbox, and on live orders only when the quote's warnings offer it.
5. **create_draft_build** (free). Show the human: total, lead time, where each part is sent from and any guardrails.
   "Order that again", or 50 more after a good sample? Send `repeat` with the earlier build's id, and `quantity` if it changes.
6. Only after the human says yes: **commit_build** with `confirm: true`, the `confirm_token`, and a UUID
   `idempotency_key` you reuse on retries. Wallet short? **pay_for_build** returns a card checkout link
   for that one order; give it to the human, and the order goes to suppliers once the card payment clears, usually about three business days. Tell them to
   add that to the lead time.
   Live draft with an estimated price? We confirm it with the supplier first. Check **get_build_status** later: when
   `price_request.status` is `confirmed`, make a new draft from `price_request.quote_id` and show the human that total.
7. **get_build_status** to track; share tracking numbers when shipped.

## Rules
- Never commit or pay without explicit human confirmation of the total.
- Damaged, defective or wrong goods: **report_problem** within 5 days of delivery, with photos of the item
  and its packaging. Faults that could not be seen on arrival: within 30 days. Mekrix chooses between a reprint and a refund.
- Runs over 10 units need a sample first (one, or the smallest run it is sold in), or the human approves at `approval_url`.
- Cards, flyers, labels and runs of stickers are sold in set quantities: the quote says when it is for more than you asked. Tell the human.
- A quote warning that starts "Taken as" says how an everyday name was read ("aluminum" as aluminium_5052). Check it with the human.
- A field we don't know is an error, never dropped. Put what has no field (infill, stitching, a fold) in `note`, and give sizes in
  `dimensions_mm` or with their unit. Ask the human for a unit that is missing; don't guess it.
- On any error, follow `error.remediation` exactly; `retryable: true` means retry with backoff.
- AI-generated images: check `FAKE_TRANSPARENCY` (baked-in checkerboard) and `LOW_RESOLUTION`; fix with a
  background-removal or upscaling model before ordering.
- AI-generated meshes: fix `NON_MANIFOLD` (e.g. `trimesh` `fill_holes`, Blender 3D-Print Toolbox) and check
  units (STL is unitless; services assume mm).

## Building it into the user's own app or shop
Read `https://mekrix.com/make/your-own-shop.md` first. Use the REST API with an agent key that has spending limits, the customer's address as `destination`,
and the shop's own order number as `reference` and in the idempotency key. Write and test it with a sandbox key.

## Recipes
Ready-made manifests: **list_templates** (or `GET /api/v1/templates`). Python client: `pip install mekrix`, or `curl -O <server>/sdk/mekrix.py`;
TypeScript: `npm install mekrix`, or `<server>/sdk/mekrix.ts`. Check a manifest without a key: `POST /api/v1/manifest/check`.
Calling the REST API from Python's `urllib`? Set a User-Agent: Cloudflare rejects the default `Python-urllib` one.

## Examples
- "Print this figurine" → additive/fdm (or sla for detail), STL from the 3D model.
- "Build five of the sensor we designed" → electronics/finished_product, quantity 5, the ZIP described in step 1.
- "Make 5 of this board and a case" → electronics/pcb quantity 5 + additive/fdm enclosure in one manifest.
- "Make me 250 business cards" → print_and_publishing, product business_card, a two-page PDF.
- "Make 50 keychains of my cat" → soft_goods_and_merch, product acrylic_keychain, size 50mm, a transparent PNG.
- "Get 100 enamel pins of our logo" → soft_goods_and_merch, product enamel_pin, size 1.25in, color Gold (the metal). US addresses, 100 or more. For fewer, or the UK, product metal_pin.
- "Put our logo on 100 tote bags" → soft_goods_and_merch, product tote_bag, quantity 100, the logo as a one-color SVG: far cheaper than a PNG. UK addresses. Also mug, water_bottle, notebook, metal_pen, umbrella. A pen takes full color.
- "Get 12 navy polo shirts for the staff" → soft_goods_and_merch, product polo_shirt, one item for each size. UK addresses.
- "Print 100 programmes for our concert" → print_and_publishing, product saddle_stitch, material 80_coated for color, one PDF in reading order with the pages in fours.
- "Send a mug to each of my six teammates" → six items with product mug, quantity 1 and a `deliver_to` each, or one item whose `deliver_to` is the list of addresses.
- "Turn this story into a hardcover book" → print_and_publishing, product hardcover, size A4, interior + cover PDFs.
