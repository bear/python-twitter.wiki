If your coming from the previous versions of python-twitter (pre v1.0) and are trying to migrate to v1.0, here are some tips and gotchas.

## Removed Methods
* `GetTrendsDaily`
* `GetTrendsWeekly`
* `GetFriendsTimeline`
* `GetFeatured`
* `GetUserByEmail`

##New Methods
* `GetHomeTimeline`
* `GetRateLimitStatus`

##Gotchas
* Some methods now require named parameters. This was done because the prior method would "guess" if the parameter was a user id or a screen name.
** 'GetLists'
** 'createFriendship'
** 'DestroyFriendship'
* Any method that used the page parameter has been converted to use cursor or since_id.