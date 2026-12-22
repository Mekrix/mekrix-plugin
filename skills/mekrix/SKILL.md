---
name: mekrix
description: Turn a design into a delivered physical object. Use when the user wants something 3D printed, laser cut, CNC machined, a PCB fabricated or assembled, a book/manual/poster/canvas/mug/t-shirt printed, custom boxes made, or several of these kitted into one parcel. Quotes, DFM checks, orders and tracking through the Mekrix MCP server or REST API.
---

# Making things physical with Mekrix

Server: `https://mekrix.com/mcp` (OAuth or `Authorization: Bearer pb_sandbox_…`).
No key yet? Use `/mcp/public` → `sandbox_signup`, or `POST /api/v1/sandbox/signup`.

## Workflow (always in this order)
1. **Design file.** Export the right format: STL/3MF for 3D printing, DXF/SVG (mm, text as outlines) for laser
   cutting, STEP for CNC, a flat Gerber ZIP (+ BOM/CPL CSVs for assembly) for PCBs, PDF with 3 mm bleed for
   books and packaging, PNG/JPG at ≥150 DPI (ideally 300) for prints and merch.
2. **upload_file** (public HTTPS url, or base64 for files under ~1 MB) → `file_id` + analysis.
3. **validate_design** → apply every `suggested_fix`, re-export, re-upload, re-validate until `pass: true`.
4. **get_quote** with all items in one manifest (mixed domains are fine). Add a
   `{"domain":"packaging_and_kitting","process":"kitting"}` line for one consolidated parcel.
5. **create_draft_build** (free). Show the human: total, lead time, suppliers and any guardrails.
6. Only after the human says yes: **commit_build** with `confirm: true`, the `confirm_token`, and a UUID
   `idempotency_key` you reuse on retries. Wallet short? **pay_for_build** returns a card checkout link
   for that one order; give it to the human, and the order is placed once they pay.
7. **get_build_status** to track; share tracking numbers when shipped.

## Rules
- Never commit or pay without explicit human confirmation of the total.
- Damaged, defective or wrong goods: **report_problem** with photos (reprint or refund guarantee).
- Runs over 10 units need a 1-unit sample first, or the human approves at `approval_url`.
- On any error, follow `error.remediation` exactly; `retryable: true` means retry with backoff.
- AI-generated images: check `FAKE_TRANSPARENCY` (baked-in checkerboard) and `LOW_RESOLUTION`; fix with a
  background-removal or upscaling model before ordering.
- AI-generated meshes: fix `NON_MANIFOLD` (e.g. `trimesh` `fill_holes`, Blender 3D-Print Toolbox) and check
  units (STL is unitless; services assume mm).

## Recipes
Ready-made manifests: **list_templates** (or `GET /api/v1/templates`). Python client: `curl -O <server>/sdk/mekrix.py`;
TypeScript: `<server>/sdk/mekrix.ts`. Check a manifest without a key: `POST /api/v1/manifest/check`.
Calling the REST API from Python's `urllib`? Set a User-Agent: Cloudflare rejects the default `Python-urllib` one.

## Examples
- "Print this figurine" → additive/fdm (or sla for detail), STL from the 3D model.
- "Make 5 of this board and a case" → electronics/pcb quantity 5 + additive/fdm enclosure + kitting.
- "Turn this story into a hardcover book" → print_and_publishing, product hardcover, size A4, interior + cover PDFs.
