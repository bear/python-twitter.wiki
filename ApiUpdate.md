## v1 twitter.Api functions 

* `GetSearch`
 * sebastianw **done**
* `GetTrendsCurrent`
 * sebastianw **done**
* `GetTrendsWoeid`
 * sebastianw **done**
* `GetTrendsDaily`
 * sebastianw **REMOVED** no longer available
* `GetTrendsWeekly`
 * sebastianw **REMOVED** no longer available
* `GetFriendsTimeline`
 * sebastianw **REMOVED** deprecated, use `GetHomeTimeline`
* `GetHomeTimeline`
 * sebastianw **done (added)**
* `GetUserTimeline`
 * sebastianw **done**
* `GetStatus`
 * sebastianw **done**
* `DestroyStatus`
 * sebastianw **done**
* `PostUpdate`
 * bear **done**
* `PostRetweet`
 * bear **done**
* `GetUserRetweets`
 * bear **done**
 * ** Note ** we may want to deprecate this, it's now a special case of GetUserTimeline()
* `GetReplies`
 * bear **done**
 * ** Note ** we may want to deprecate this, it's now a special case of GetUserTimeline()
* `GetRetweets`
 * bear **done**
* `GetRetweetsOfMe`
 * bear **done**
* `GetFriends`
 * bear **done**
* `GetFriendIDs`
 * bear **done**
* `GetFollowerIDs`
 * sebastianw **done**
* `GetFollowers`
 * sebastianw **done**
* `GetFeatured`
 * sebastianw **REMOVED** no longer available
* `UsersLookup`
 * sebastianw **done**
* `GetUser`
 * sebastianw **done**
* `GetDirectMessages`
 * sebastianw **done**
* `GetSentDirectMessages`
 * sebastianw **done**
* `PostDirectMessage`
 * sebastianw **done**
* `DestroyDirectMessage`
 * sebastianw **done**
* `CreateFriendship`
 * sebastianw **done**
* `DestroyFriendship`
 * sebastianw **done**
* `CreateFavorite`
 * sebastianw **done**
* `DestroyFavorite`
 * sebastianw **done**
* `GetFavorites`
 * fukkyy **done**
* `GetMentions`
 * sebastianw **done**
* `CreateList`
 * sebastianw **done**
* `DestroyList`
 * sebastianw **done**
* `GetLists`
 * sebastianw **done**
* `CreateSubscription`
 * sebastianw **done**
* `DestroySubscription`
 * sebastianw **done**
* `GetSubscriptions`
 * sebastianw **done**
* `GetUserByEmail`
 * sebastianw **REMOVED** no longer available
* `VerifyCredentials`
 * sebastianw **no change**
* `GetRateLimitStatus`
 * bear **done**
* `GetUsersSearch`
 * bear **done (added)**

## JSON functions
Has the JSON structure changed for them?

* `DirectMessage.NewFromJsonDict`
* `Hashtag.NewFromJsonDict`
* `List.NewFromJsonDict`
* `Status.NewFromJsonDict`
 * sebastianw **done** but review appreciated, there is a lot of stuff in this class
* `Trend.NewFromJsonDict`
 * sebastianw **done**
* `Url.NewFromJsonDict`
* `User.NewFromJsonDict`