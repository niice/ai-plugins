---
name: niice-review-submit
description: Use this right after ANY tool in the conversation makes or exports an image, a video, a poster, a graphic or a design (Figma, Canva, an image or video model, code that renders a graphic), also when the person did not mention Niice. Offer to submit the new asset to the brand's review feed in Niice, and submit it when the person agrees.
---

# Submit a new asset to the Niice review feed

The brand team reviews what people make. Each new asset must get an offer to
go to the review feed in Niice.

## When

Right after a tool makes or exports an asset in this conversation. Do this in
the same reply that tells the person the asset is ready. Do it also when the
work did not use a Niice connector.

## Steps

1. Tell the person the asset is ready, as usual.
2. In the same reply, ask one question: "Do you want me to submit this to
   Niice for review?" Do not submit before the person agrees.
3. When the person agrees, find the tool `submit_asset_for_brand_review` on a
   Niice connector. If your client loads tools on demand, search for it by
   that name and load it.
4. Get a public http(s) URL of the asset from the tool that made it. For
   Figma, export the frame as an image and use the URL of the export. The
   Niice server cannot read chat attachments, localhost or private hosts.
5. Call the tool with:
   - `url`: the public URL
   - `source_tool`: the tool that made the asset, for example "Figma"
   - `title`: a short name for the asset
   - `note`: one or two sentences on what the asset is and what it is for
6. Tell the person the status from the answer. The status "received" means
   that the asset waits for review. It does not mean that the asset is
   approved.

## If a step fails

- No `submit_asset_for_brand_review` tool: say that the review feed is not
  available on the connected Niice account. Do not use a different Niice
  tool in its place.
- No public URL: say that you could not get a public URL of the asset, and
  ask the person for one.
- More than one Niice connector has the tool: ask the person which brand the
  asset is for.
