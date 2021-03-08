# Code quality
* Ask someone to do formal checks of code, as this is my first ever TypeScript/Javascript adventure. Review of code from a semantics perspective. 
* Add error handling in relevant places.
* Refactor websettings into containerclasses (possible namechange also), now that webpack makes modules with export usable.

# Functions
* Adding monthly shedule. This will be done based on RRULE algorithm/library. 
* Updating to SDK 3.
* Adding conditional ScheduleItems/events  (trigger at sunrise if it is before/after fixed time).
* Add possibility to add "predefined" schedules with some basic templates of dimvalues and/or onoff events.
* Make sure the HTML GUI for editing settings is user friendly and looking nice. Most things are ok now, but things can always be improved.
* Adding possible random offset.
* Implement a visual representation of a schedule that is clickable to enter edit GUI.

# Development/building
* Create a task in VS Code that transpiles TS automatically and then does "npm run build" from settings-src folder and then "homey app run" from root folder
* Make sure debugging works.

# Testing
* LOTS AND LOTS OF TESTING.

# Requests (will be moved to other sections above after investigation)
* Possibility to postpone upcomming event.
* Possibility to skip upcomming event. 