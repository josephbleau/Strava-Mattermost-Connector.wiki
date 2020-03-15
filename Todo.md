	• When a user registers for the first time they should be presented with configuration options. 
		○ DONE Mattermost hook configuration
		○ Which types of activities do they want shared
			§ All
			§ Runs
			§ Swims
			§ Bikes
		○ Display name (what is shared with Strava)
		○ Which types of activity details do they want shared
			§ All
			§ Pace
			§ Distance
			§ Time
			§ Map/Route
			§ Achievements
	• DONE Error if activities read all scope is not provided during initial authorization
		○ Ended up not being relevant
	• DONE Login with Strava to configure existing account 
	• DONE Move authorization flow from sending a message to the channel to sending a DM to the user on that server instead.
	• Slack integration (SHOULD WORK, NEED TO TEST)
	• Ability to "save/share" specific mattermost configurations, or generate a link that lets others use the same configuration, this way people wont have to individually type in the webhook, url, port etc if they're on the same server
		○ This was working, removed in new oauth flow branch, need to rebuild
	• UI Improvements, Literally everything is ugly
	• MOVE THIS TO ISSUES