---
name: niice-review-submit
description: Send an image, a video or a design to the Niice review feed, where the brand team reviews it against the brand. Use when the person asks to send an asset to Niice, to get it reviewed or approved, or to check it against the brand. Also use when you finish an asset for this brand's work (a campaign, a social post, a poster, a product page) to offer a review one time with offer_asset_for_brand_review, a card with a preview and a "Send for review" button. Do not submit an asset unless the person tells you to.
---

# Send an asset to the Niice review feed

The brand team reviews what people make against the brand. The review feed
in Niice is where they do it.

## When

- **The person asks.** The person asks to send an asset to Niice, to get it
  reviewed or approved by the brand team, or to check it against the brand.
  Show the card, or submit when the person tells you in words to send it.
- **You finish brand work.** You finish an asset for this brand's work, for
  example a campaign image, a social post, a poster or a product page. Offer
  the review one time for that asset, with the card. Do not offer it for a
  draft.

Do not offer a review for work that is not for this brand, for example a
birthday card, a test or personal work. Do not offer it again when the
person selects "Not now" or says no.

## One entry, or a set

One call makes one entry on the review feed. An entry is one asset, or a set
of assets that belong together, for example a poster in three sizes or the
pages of one document. For assets that do not belong together, make one
entry for each.

## The card is the question

The card stores nothing in Niice. Niice gets the files only when the person
clicks "Send for review". "Not now" closes the card and sends nothing.

When the card can send the files, do not also ask "do you want to send this
for review?" in text, with a question tool or with a form of your client.

For a file that you hold and cannot pass, do not show a card. See "A file
that you hold" below.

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
     - `file_id`: a file that is in Niice already, for example a file of the
       brand portal. Do not upload a file to Niice only to show the card: the
       file is then stored before the person decides.
   - `source_tool`: the tool that made the assets, for example "Figma"
   - `title`: a short name for the entry
   - `note`: one or two sentences on what the entry is and what it is for
3. The tool shows the person a card with a preview of each file and a "Send
   for review" button. The person decides in the card. Say in one short
   sentence that the card sends the asset for review.
4. Do not submit the entry yourself. Only when the person tells you in words
   to send it, call `submit_asset_for_brand_review` with the same `files`
   list. The card submits the entry when the person clicks "Send for
   review", so do not submit the same entry again.

Do not make a composition node only to get a URL.

## A file that you hold

A file that you hold (in your workspace, on a design canvas, in an artifact,
a chat attachment) with no public URL, and too large for `content`, cannot go
on the card. Only you can upload it, and Niice must not get it before the
person agrees. If one file of an entry is like this, do not show a card for
the entry.

1. If the person did not ask for a review, ask ONE short question, for
   example: "Do you want me to send poster.png to Niice for review?"
2. Do not upload anything before the person tells you to send it.
3. When the person tells you to send it, upload each file to Niice with
   `request_file_upload` and `save_file`, with no `page_id`.
4. Call `submit_asset_for_brand_review` one time, with the file ids of all
   the files of the entry, and `source_tool`, `title` and `note`.
5. Tell the person the status from the answer. The status "received" means
   that the entry waits for review. It does not mean that the asset is
   approved.

Each entry needs its own consent. Do not send later assets of the
conversation without asking, also when the person sent an earlier one.

## If the connector has no `offer_asset_for_brand_review` tool

1. If the person did not ask to send it, ask one question: "Do you want me
   to submit this to Niice for review?" Do not submit before the person
   agrees.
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
- You cannot pass a file: ask in one question, as in "A file that you
  hold".
- More than one Niice connector has the tool: ask the person which brand the
  asset is for.
