The services exposed should be corresponding to the front end tabs and tab items.

The top services should be:

1. /me (corresponds to Snap415UserProfile entity)

2. /updates (corresponds to Snap415UserTaxEvents entity)

3. /deals (corresponds to Snap415UserDeals entity)

4. /overview (corresponds to a summary of Snap415UserTaxEvents entity)


The client should not request a service such as FB profile or FB posts. The server will use the token to retrieve the FB information, and then construct Snap415UserProfile, Snap415UserPosts, and after analysis, construct Snap415UserTaxEvents and Snap415UserDeals
