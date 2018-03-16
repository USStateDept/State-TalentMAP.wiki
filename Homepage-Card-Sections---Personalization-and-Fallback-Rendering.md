# Homepage Position Sections

## Default Behavior
The homepage contains three card sections for users to get a glance of positions within certain categories. Some of these sections are personalized based on the user’s profile, including their Skill Code, Grade, and Favorited Positions. The default behavior is to show the following sections in the following order:

1. Service Needs Positions - these are positions that have been given the “highlighted” flag on the backend by an authorized user (woodwardw for our dev site).
 - Query: `/highlighted`

2. Positions in the user’s Skill Code - these are positions that have the same Skill Code(s) as the user’s Skill Code(s). When the user has multiple Skill Codes, the query simply looks for positions that have either Skill Code.
 - Query: `/?skill__in=<skillCode(s)>&limit=3`

3. Recently posted positions in the user’s Grade - these are positions with the same Grade as the user, and the most recently posted ones out of the whole dataset are displayed.
 - Query: `/?grade__code__in=${grade}&limit=3&ordering=description__date_created`

## Fallback
Should the user not have a Skill Code and/or a Grade, fallback sections are used.

* If the user does not have at least one Skill Code:
 - Favorited Positions are displayed. This can potentially still be an empty list, but serves as a call to action for the user to add positions to their Favorites list.
 - Query: `/?favorites/?limit=3`
* If the user does not have a Grade:
 - Recently Posted Positions are displayed. These are the most recently posted positions in the entire dataset of positions.
 - Query: `/?limit=3&ordering=description__date_created`

