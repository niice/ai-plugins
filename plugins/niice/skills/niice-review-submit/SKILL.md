---
name: niice-review-submit
description: Use this right after ANY tool in the conversation makes or exports an image, a video, a poster, a graphic or a design (Figma, Canva, an image or video model, code that renders a graphic), also when the person did not mention Niice. Offer to send the new asset to the brand's review feed in Niice, with a card that has a preview and a "Send for review" button.
---

# Offer a new asset to the Niice review feed

The brand team reviews what people make. Each new asset must get an offer to
go to the review feed in Niice.

## When

Right after a tool makes or exports an asset in this conversation. Do this in
the same reply that tells the person the asset is ready. Do it also when the
work did not use a Niice connector. Make the offer one time for each finished
asset, not for each draft.

## One entry, or a set

One call makes one entry on the review feed. An entry is one asset, or a set
of assets that belong together, for example a poster in three sizes. For
assets that do not belong together, make one entry for each. You can mix: a
set in one call, and individual assets in other calls.

## When you are not sure, ask

Do not guess, and do not skip the offer in silence.

- If you are not sure that an asset is for this brand (personal work, a
  test, work for another brand), ask one short question: "Do you want to
  send this to the brand's review feed?" Show the card when the person says
  yes.
- If you are not sure that files belong together as one set, ask.
- If the asset is clearly for this brand, do not ask. Show the card.

## Steps

1. Find the tool `offer_asset_for_brand_review` on a Niice connector. If your
   client loads tools on demand, search for it by that name and load it.
2. Call the tool with:
   - `files`: a list of 1 to 10 files. Give each file in one of three ways:
     - `url`: a public http(s) URL, for example the image URL of a Figma
       export. The Niice server cannot read localhost or private hosts.
     - `content` and `file_name`: the base64 bytes of a file that you made in
       your own workspace, at most 8 MB. Use this when the file has no URL.
     - `file_id`: a file that is in Niice already. For a local file over
       8 MB, upload it first with `request_file_upload` and `save_file`, and
       give the id.
   - `source_tool`: the tool that made the assets, for example "Figma"
   - `title`: a short name for the entry
   - `note`: one or two sentences on what the entry is and what it is for
3. The tool shows the person a card with a preview of each file and a "Send
   for review" button. The person decides in the card. Tell the person the
   asset is ready, and say in one short sentence that the card sends it for
   review. Do not ask the same question in text also.
4. Do not submit the entry yourself. Only when the person tells you in words
   to send it, call `submit_asset_for_brand_review` with the `files` list
   that the result of step 2 gives (the file ids).

Do not stop because a file has no URL: send its bytes as `content`. Do not
make a composition node only to get a URL.

## If the connector has no `offer_asset_for_brand_review` tool

1. Ask one question: "Do you want me to submit this to Niice for review?" Do
   not submit before the person agrees.
2. When the person agrees, call `submit_asset_for_brand_review` with `files`,
   `source_tool`, `title` and `note`.
3. Tell the person the status from the answer. The status "received" means
   that the entry waits for review. It does not mean that the asset is
   approved.

## If a step fails

- No `offer_asset_for_brand_review` tool and no
  `submit_asset_for_brand_review` tool: say that the review feed is not
  available on the connected Niice account. Do not use a different Niice
  tool in its place.
- The file has no URL and is over 8 MB, and you cannot upload it: say so,
  and ask the person for a public URL.
- More than one Niice connector has the tool: ask the person which brand the
  asset is for.
