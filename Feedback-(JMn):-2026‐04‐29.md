Definition:
Archive = Full Collected Set of Books and Data

## THOUGHTS/IDEAS:

1. Need to Create a FAQ Page

Added a placeholder, but definitely need more content.

2. Need to Create a Terms/Abbreviations Page

3. Friend Lists - Are we going to allow friends or even groups? **[HW: Still thinking about the social features, friends, privacy settings, what gets shared to friends or the public community etc.]**

Social features still in planning.

4. Privacy Settings - Even if I'm friends, do I allow the sharing of my collection with others?  (Is that to touchy of a subject that we don't even want to get in the middle of or deal with?)

Privacy settings still in planning, will be tied to social features.

5. How do we keep track of the ACTUAL # of titles that exist and what has been read by the users?  Example, 1000 titles exist in the entire timeline, but I also own 5 copies of Darth Plagueis. How do we code system to track that I've read that title, but my collector's editions will be unread.  Does special editions all roll up to the Master Data level.  Maybe a way to think of it is that the "Master Data" consists of 1 Version of that title for true data accuracy.
Darth Plagueis
 - Hardcover = Read
 - Paperbak = Searching For
 - Essential Legends Paperback - Owned, unread
 - Inkstone - Owned, Unread, Never gonna read because it's a collectors item

Supported in Readling List feature.

We could look at adding a `Condition` field for collectedItem, this would allow a user to categorize the condition of their book.

6. Users currently pull books they own into their "Collected Items".  Do we allow users to pull books into their "UnCollected Items". 

We allow them to remove books from their collection, unless you mean something else? Are talking about a list of books removed from a user's collection?

7. If #6 is a Yes, then we need to think about what choices they get for them. Ex: Want to Read, Searching for Paperback, Searching for hardcover, Grail Item.

Wishlist feature or Bounty Board feature?

8. Maybe then we also allow users to mark a book available to sell, and system bounces both data sets off each other and sends message to person "searching for" and gives them the option to reach out.  BUT, then how do we protect people, so maybe what just started as a neat idea isn't actually feasible.  I still like #6/#7 though, because I always add books I don't have to my list and I color code them differently.

9. Does a universal code exist to limit the use of bad words as username?  Just changed mine to Deez Nutz and it worked.  Not sure if we even need to worry about that kind of stuff, but may want to.

I added a profanity filter library that the display name gets checked against before it gets saved it should catch most of the blatant ones.

10. On website, under profile, I see where i can update my display name, but not my actual name or my email.  What if someone gets married and their last name changes.  We should allow them to edit that. Or what if they change email addresses?

Email is currently the unique ID for a user, changing it is not supported right now.

Additional ideas:

Rank Progression:  

System to generate an announcement or banner on your home screen when you reach a new level.
- If we have friends and choose to share our collections or announcements with them, does the rank increase get shared with people on the friends list.

For that matter, when i add a book to my collection, does it share that data with friends if I have the Privacy setting set to allow?

Potentially we could have a "Friends Recent Activity" widget on the Home page. The system does keep an audit log of all transactions (create/edits/remove) that happen on the site.
