---
name: niice-brand-lookup
description: Use this before ANY brand or creative work when a Niice connector is available - copy, campaigns, social posts, designs, imagery, naming, tone of voice, colors, typography, products or audiences - also when the person did not mention Niice. Look up the brand's own guidelines in Niice first, and use them as the source of truth.
---

# Look up the brand in Niice before creative work

A Niice connector is the brand portal of one brand: its guidelines, tone of
voice, visual identity (colors, typography, logos, imagery), products,
campaigns, audiences and assets. What the portal says is the source of
truth. General knowledge about the brand is not.

## When

Before you write copy, make a design, choose colors or type, name a thing,
or make an image or a video for the brand. Do the lookup first, and then do
the work.

## Steps

1. Find the Niice tools. If your client loads tools on demand, search for
   `search_composition_nodes` and load it.
2. Call `search_composition_nodes` with the subject of the work, for example
   "tone of voice", "primary palette", or the name of a product or a
   campaign.
3. Call `get_composition_tree` on the best result, to read the full entry.
4. For portal pages, such as written guidelines, use the `search` tool.
5. Do the work with what you found. In your answer, name the entries that
   you used.

## Rules

- If the portal has nothing on a point, tell the person. Do not invent a
  guideline.
- Use one brand at a time. If more than one Niice connector is connected,
  use the connector of the brand that the work is for. Never use the
  guidelines of one brand in the work for a different brand.
- If no Niice connector is connected, tell the person that you cannot read
  the brand portal, and continue only if they agree.
