
1. Scrubbing for audibles?  Only 1 Darth bane has it



2. A new Dawn, check out the trade paperback.  It’s actually a tall rack, not a TPB. 

Unfortunately, the data importer seems to return `tb` as the format/binding code, which gets interpreted as TPB format. I've added `Tall Rack` as a format, but it'll have to be a manual process to correct these situations.

I could try adding some "fuzzy logic" in the importer to tell it to set `Tall Rack` format using the following conditions:
- Publisher is one of:  (Random House Worlds, Del Rey)
- Format is `tb`
- Publication date after: X (we'd need to decide on which day that the publisher started producing the Tall Racks)

3. When adding books to event, can’t tell what is Inkstone versus a normal hardcover



4. Is there an easier path to add books?  Currently 3 clicks per book 

Just added a bulk add to collection feature (May 28, 2026).

5. Comic marvel hardcover omnibuses have two covers usually. Are they same ISBN? Should we ensure we have both?

They have the same ISBN. We can add both, just need to source the images for the variant covers.

6. Credit at top of screen don’t look right



7. Option to add book to Wishlist

Wishlist is on the roadmap.