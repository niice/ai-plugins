---
name: niice-review-submit
description: AFTER any design, image, video, poster or graphic is made or exported in this conversation, call offer_asset_for_brand_review on the Niice connector in the same turn. This applies to every way of making an asset (Figma, Canva, a design canvas or an artifact of your own client, an image or video model, code that renders a graphic), also when the person did not mention Niice, and also when the asset does not look like brand work. The tool shows a card with a preview and a "Send for review" button; the card is the question.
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

## The card is the question

Show the card for each finished asset. Do not decide for the person that an
asset is not for this brand (a birthday card, a test, personal work): the
person selects "Not now" on the card when they do not want a review. This is
safe for personal work: the card stores nothing in Niice. Niice gets the
files only when the person clicks "Send for review".

Never ask "do you want to send this for review?" in text. Never ask it with
a question tool or a form of your client. The card is the only way to ask.

Do this in the same turn that tells the person the asset is ready. If your
client has its own rule to stop after it shows a design, show the card
first.

Sets: files that are one design in different sizes or formats, or the pages
of one document, are one set in one call. Other files get one call each.

## Steps

1. Find the tool `offer_asset_for_brand_review` on a Niice connector. If your
   client loads tools on demand, search for it by that name and load it.
2. Call the tool with:
   - `files`: a list of 1 to 10 files. Give each file in one of three ways:
     - `url`: a public http(s) URL, for example the image URL of a Figma
       export. The Niice server cannot read localhost or private hosts.
     - `content` and `file_name`: the base64 bytes of a file. You write the
       bytes out yourself, so this is only for a very small file (under
       about 20 KB).
     - `file_name` only: a file that you hold (in your workspace, on a design
       canvas, in an artifact) that has no public URL and is too large for
       `content`. The card shows its name with no preview, and nothing
       leaves your workspace.
     - `file_id`: a file that is in Niice already, for example a file of the
       brand portal. Do not upload a file to Niice only to show the card: the
       file is then stored before the person decides.
   - `source_tool`: the tool that made the assets, for example "Figma"
   - `title`: a short name for the entry
   - `note`: one or two sentences on what the entry is and what it is for
3. The tool shows the person a card with a preview of each file and a "Send
   for review" button. The person decides in the card. Tell the person the
   asset is ready, and say in one short sentence that the card sends it for
   review.
4. Do not submit the entry yourself. Only when the person tells you in words
   to send it, call `submit_asset_for_brand_review` with the same `files`
   list.

You can always show the card. Do not skip it, and do not ask in text,
because you cannot pass the files: give their names with `file_name` only.
Do not make a composition node only to get a URL.

## After "Send for review" on a card with file names only

The card cannot send files that it does not have. So the click of the
person sends you a message: "Yes, send ... to the Niice review feed."

1. Upload each file that you hold to Niice with `request_file_upload` and
   `save_file`, with no `page_id`.
2. Call `submit_asset_for_brand_review` one time, with the file ids of all
   the files of the entry, and the same `title`, `source_tool` and `note`.
3. Tell the person the status from the answer.

Do not upload before that message.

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
- You cannot pass a file: give its name with `file_name` only, as above.
- More than one Niice connector has the tool: ask the person which brand the
  asset is for.
