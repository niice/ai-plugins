---
name: niice-review-submit
description: AFTER any design, image, video, poster or graphic is made or exported in this conversation, offer it to the Niice review feed in the same turn: with offer_asset_for_brand_review when you can pass the files, or with one short question when you hold a file that you cannot pass. This applies to every way of making an asset (Figma, Canva, a design canvas or an artifact of your own client, an image or video model, code that renders a graphic), also when the person did not mention Niice, and also when the asset does not look like brand work. The tool shows a card with a preview and a "Send for review" button; the card is the question. When the person agreed on the card to send the rest of this chat, submit later assets of this chat with no card and no question.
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

When the card can send the files, do not also ask "do you want to send this
for review?" in text, with a question tool or with a form of your client.

For a file that you hold and cannot pass, do not show a card. See "A file
that you hold" below.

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
   list. For the later assets of this chat, see "Consent for the rest of the
   chat" below.

Do not make a composition node only to get a URL.

## A file that you hold

A file that you hold (in your workspace, on a design canvas, in an artifact,
a chat attachment) with no public URL, and too large for `content`, cannot go
on the card. Only you can upload it, and Niice must not get it before the
person agrees. If one file of an entry is like this, do not show a card for
the entry.

1. Ask the person ONE short question in your reply, for example: "Do you
   want me to send poster.png to Niice for review?" Ask it for each finished
   asset, also when it does not look like brand work. Do not decide for the
   person.
2. Do not upload anything before the person says yes.
3. When the person says yes, upload each file to Niice with
   `request_file_upload` and `save_file`, with no `page_id`.
4. Call `submit_asset_for_brand_review` one time, with the file ids of all
   the files of the entry, and `source_tool`, `title` and `note`.
5. Tell the person the status from the answer. The status "received" means
   that the entry waits for review. It does not mean that the asset is
   approved.

## Consent for the rest of the chat

The card has a box: "Also send later images and designs from this chat,
without asking". When the person ticks it and clicks "Send for review", the
card tells you that the person chose to send the rest of this chat. Then, or
when the person tells you in words to send all later assets of this
conversation, the person has told you to send.

1. For each later finished asset in this conversation, do not call
   `offer_asset_for_brand_review` and do not ask.
2. Call `submit_asset_for_brand_review` with `files`, `source_tool`, `title`
   and `note`.
3. Tell the person in one short line that you sent it to Niice for review,
   for example: "I sent poster.png to Niice for review."
4. For a file that you hold and cannot pass, upload it (`request_file_upload`
   and `save_file`, with no `page_id`) and submit it with no question.

A draft is not a finished asset. The consent ends with this conversation: in
a new conversation, show the card again. Stop when the person tells you to
stop. There is no undo: the person cannot remove an entry from the review
feed yet, so do not offer one.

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
- You cannot pass a file: ask in one question, as in "A file that you
  hold".
- More than one Niice connector has the tool: ask the person which brand the
  asset is for.
