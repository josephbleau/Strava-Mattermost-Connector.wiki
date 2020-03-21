## Worklog (keeping track of what I've done each day)
* 3/21/2020
	* Updated the layout of the message that gets posted to MM
* 3/20/2020
	* Add configuration options so that users can specify what types of activities to share
* 3/19/2020
	* Updated stylesheet so that it sorta follows Strava theme 
	* Application now creates an event subscription on startup, this is cool because it means I can switch which app strava is targeting (my local or the heroku app) pretty easily.
* 3/18/2020
	* Use redis template (spring data) instead of jedis directly. 
* 3/17/2020
	* Implemented token refreshing. The same oauth token used to authenticate the user is used to make strava api callouts and even if it expired, so if a user authenticates and then two days later the token expires the strava callouts will fail. I've implemented a simple token refresh callout service.
* 3/16/2020
	* When a user authenticates they do so over OAuth and we store their current token in Redis to be used whenever we need to make a Strava API call for that user. These tokens expire, and unless the user revisted the application and re-authenticated the token would be invalid. I implemented a simple refresh service and the app now checks if the token is expired before attempting strava callouts, and if it is expired it refreshes it and stores the new token in redis.
* 3/15/2020 (merged back to master)
	* Fixed configuration and registration flow
Uses code-based verification (code is sent to user on MM)	
	* Added back settings code sharing so MM server details can be shared between users
	* API token provided to java strava is now stored in redis, still need token refresh logic
* 3/14/2020 (branch: auth_flow)
	* Got spring security oauth authentication flow working with Strava and my application. Flows are currently busted, but we can auth now and hold on to the principal containing their api token and athlete id. Fixing the flows will be a little tedius but overall straight forward at this point! Needed to write considerably less custom code than I expected, only needed to implement a OAuth2UserService for creating the Authentication object with the attributes I wanted.
	* Started refactoring the verification/config flow, we're now sending codes to the user on MM via dm instead of sending a link to click
* 3/12/2020 (branch: auth_flow)
	* Progress! Using Spring Security OAuth2 client support I am able to redirect to Strava and back to our application when a protected resource is accessed. Next step is to understand how to put an AuthenticationProvider in place that will take the code returned and associate it with a user in our Redis repository.
* 3/11/2020 (branch: auth_flow)
	* Banged head against Spring Security architecture trying to understand how to do an Oauth flow that was not just "working", but done in a way that is idomatically spring-like, using Spring Security.
* 3/9/2020
	* Updated settings page layout slightly
	* When registration flow ends we now present a URL which can be given to others to help them register with their mattermost server
* 3/8/2020
	* Refactored registration flow!
	* User can now provide their own mattermost details (it was being stored before, but provided automatically)
	* Added 'verified' field to the user details, removed the notion of storing user:code keys, only using user:athleteId now.
Using google static map api we're now displaying a preview of the route in the MM message!
* 3/7/2020
	* Installed Linux for Windows so I could run redis locally
	* Store mattermost configuration details for a user now instead of only their strava token, this will allow the app to accommodate multiple mattermost servers across multiple users
* 3/5/2020
	* Added thymleaf 
	* Created views for all of the pages in the existing flow (welcome, register, verify, done)
	* Added redis
	* Now persisting tokens into redis store
	* Got rid of h2 
* 3/3/2020
	* Hosting on heroku
	* Cleaned up properties
	* Refactored / simplified services
	* Added h2 for persisting tokens
	* Got registration / auth strava flow working
	* Runs now posting title to MM
* 3/2/2020
	* Create repo
	* Create Strava App (got client id, secret, etc)
	* Use ngrok to expose webhook
	* Setup VM with Ubuntu to run MM server
	* Codebase started, currently posting to MM and responding to Strava webhook subscription + events
