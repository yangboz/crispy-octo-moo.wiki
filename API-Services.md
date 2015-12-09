The services exposed should be corresponding to the front end tabs and tab items.

##The top services should be:

Glance at: 

http://ec2-54-218-63-45.us-west-2.compute.amazonaws.com:8083/api/static/index.html

Service items:

//EITCCreditService
//IncomeCategoryService
//FilingCategoryService
//ChildrenCategoryService
//EVCreditService
//MortgageInterestService
//ChildrenKeywordsService
//UserProfileService
//UserMeService
//FbUserProfileService
//LiUserProfileService
//OverviewService
//DealService
//CategoryDealService
//TaxEventService
//UserTaxEventService

@example: https://github.com/yangboz/crispy-octo-moo/blob/master/IonicWebApp/www/js/services.js

###1. /me 
(corresponds to Snap415UserProfile entity with token)

Snap415Token object example:

<code>
{"id": "10206030920185106","provider": "facebook","token":"CAAKyr6YzgJcBAHObATYTsLUJuhNUbHzJcYHyH0dk2BziHQIn6Jv66sOXi8FChLLUHvQhGx0Dh8qRoB6bYdm2LiK3PdZCPlZB05u4qPv9hUNJ6EMfgYDv22ksgwLlAe2ZCoCKLDtnZBF0HZA0gAwfl30Ulahpye9VUIKecSiOMz3EVgg3QsAZCFIFL5coKlEF9PrEJRcEJeH5OLPbBUeGB5"}
</code>

###2. /events 
(corresponds to Snap415UserTaxEvents entity)

###3. /deals 
(corresponds to Snap415UserDeals entity)

###4. /overview 
(corresponds to a summary of Snap415UserTaxEvents entity)

The client should not request a service such as FB profile or FB posts. 

The server will use the token to retrieve the FB information, and then construct Snap415UserProfile, Snap415UserPosts.

And after analysis, construct Snap415UserTaxEvents and Snap415UserDeals
