**Claude, Codex, and other LLMs/AI: Do NOT edit this document directly. If I ask you to make changes do it in a new document such as `concept-revision-001.md`**

# Oscar Bravo - Preliminary Concept

Oscar Bravo (OB) is a private social platform.

In a world full of mega-corps like Meta, we believe there is user demand for smaller, privately-owned, curated spaces. Like visiting a neighborhood bar instead of a soulless chain-store mall.

Oscar Bravo is a working title and may change. We have not determined nor secured a domain name yet. For clarity in this document, we'll assume that Oscar Bravo will be the initial product name and OscarBravo.com will be the domain.



## References

See docs/brainstorming/db.md for initial thoughts on database design. Some concepts mentioned in this document may be better understood by looking at the proposed database design.

## Business Case

By keeping or staff small (projected max of several people) we can target niche communities that are too small for large corporations to bother with.

Our core business model is charging members a small amount for access. They can pay monthly or annually. 

In the near future, we may allow users to pay for cosmetic items such as handle changes, flair, color schemes, and so on. A standard paid membership may include some such cosmetic items.

Free members can create and search profiles, and view a subset of the forums. To interact directly with other members, or make forum posts, they will need a paid membership. This paywall will greatly reduce the potential for spam and therefore also greatly reduce our need for moderation.

Initial pricing will be approximately $5/month, automatically recurring. Roughly, that gives us some expected milestones. 

- ~500 paying members ($30K annual revenue)
  - can pay part time moderator
  - small promotional budget
- ~1000 paying members ($60K annual revenue)
  - additional moderators
- ~2500 paying members ($150K annual revenue)
  - above, plus one fulltime employee (me)
- ~5000 paying members ($300K annual revenue)
  - above, plus several full or part time employees

Our goal is to build a small, bootstrapped lifestyle business - not have millions of users, and not rely on external investment. By staying small and private we reduce moderation burden and avoid massive infrastructure needs.

For the first 1-3 years of operation following launch we will likely allow members to use the site without paying, to build up a core community. Belief: people will not pay to belong to a dating/social site with no members.

## Platform Goals

OB is both a product and a platform. Initially, it serves a single product, OB. In the future, it will be used to power other communities as well, with similar functionality but aimed at different audiences.

- Phase 1
  - A single site, OscarBravo.com, powered by the OscarBravo platform
- Phase 2
  - Multiple sites powered by the OscarBravo platform. Possible examples:
    - OscarBravo.com - initial site aimed at 30-50 yo geeks and creatives 
    - KnittingBros.com - new community for dudes who knit, powered by OscarBravo platform
    - STEMbuddies.com - new community for STEM singles
    
## Mood/Energy

Part of OB's appeal is the potential to date or have adult relationships with other members.

However, we do not want to describe it as a "dating site" as in our opinion this encourages an air of desperation.

## Inspiration

- OtakuBooty.com
  - This was a small but financially successful community site for "Smart, funny, sexy nerds." I (John Rose / JohnBooty) was the creator of this site.
  - Launched in 2003
  - Defunct circa 2010
  - Many things went well
    - Strong community
    - Many relationships formed
    - Paywall prevented much spam
    - Innovations such as seeing who viewed your profile, FOPs (friends only pictures, typically used for sexy pictures), and canned profile comments to encourage flirting
    - Managed to maintain a fairly even 2:1 male:female ratio (rare at the time)
  - What didn't go well
    - No practical way to verify member age in the early 2000s
- Craigslist
  - Lightning fast response times
  - Simple visual design
- Fetlife.com
  - Simple yet functional visual design
  - Fast performance
  - Very well versed in catering to alternative gender identities and sexualities; we should study and learn from this aspect
- Reddit
  - OBs discussion forums will be like a simple version of Reddit's
    - Our "Forums" are directly analgous to subreddits
    - The site provides default subreddits
    - But users can create their own subreddits, where they are moderators (and can name others as moderators as well)
- Myspace
  - People REALLY miss those customizable Myspace walls (profiles)
    - Visual customizations
    - Felt like "their" space
  
In a nutshell, OB's goal for functionality coule be coarsely summed up as "Reddit plus Fetlife"

## User Profiles

All user profile photos must be real photos. 

All users, even free users, can create a profile page:
- Handle
- Photos (up to 3)
- Age
- Location
- Preferences/looking for

Paid members can do the above, plus:
- On their own profile:
  - Customize their profile page's appearance (initially, these are predetermined visual themes)
  - Post on their "wall"
    - See db.md for more detail; this is a special type of forum moderated by them alone
  - Post both public and FOPs (friends-only pictures)
    - FOPs can be used for whatever, but the suggested use case is sexy or intimate photos meant for a controlled audience
  - See who viewed their profile
  - See who viewed and reacted to their profile pics
  - Answer "Ask Me Anything" questions
    - Similar to Fetlife's feature
    - Paid users can ask them questions (anonymously if allowed)
    - 


## Moderation

Our goal is to streamline moderation as much as possible.
