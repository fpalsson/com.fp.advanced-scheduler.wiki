# Code quality
* Ask someone to do formal checks of code, as this is my first ever TypeScript/Javascript adventure. Review of code from a semantics perspective. 
* Add error handling in relevant places.

# Functions
* Using message ID’s for translation
* Flow cards for checking state of schedule, flow cards for changing state of schedule.
* Adding monthly shedule. This will be done based on RRULE algorithm/library. 
* Updating to SDK 3, ongoing, soon done.
* Add possibility to add "predefined" schedules with some basic templates of dimvalues and/or onoff events.
* Make sure the HTML GUI for editing settings is user friendly and looking nice. Most things are ok now, but things can always be improved.
* Implement a visual representation of a schedule that is clickable to enter edit GUI.
* Make it possible to duplicate/copy schedules.
* Implement a tab showing the remaining triggers for the day.

# Development/building
* Make sure debugging works.

# Testing
* LOTS AND LOTS OF TESTING.

# Requests (will be moved to other sections above after investigation)
* Possibility to postpone upcomming event.
* Possibility to skip upcomming event. 
* Clever first of/last of UI that only allows fixed time if main trigger is solar and vice versa.
* Copy/paste of schedule events. Most likely it will be a duplication.
* Trigger schedule based on sensor values (lux).

# Possible ideas


# These are done
* Refactor websettings into containerclasses (possible namechange also), now that webpack makes modules with export usable.
* Adding conditional ScheduleItems/events  (trigger at sunrise if it is before/after fixed time).
* Adding possible random offset.
* Create a task in VS Code that transpiles TS automatically and then does "npm run build" from settings-src folder and then "homey app run" from root folder
* Implement a tab showing triggers during any day of the year (use a slider to change between all 365 days of year?)
* Add Morning Golden Hour Start and Evening Golden Hour End (-4 deg) as it is not exactly limited by dusk according to MOST sources).
* Add Blue Hour (between -8 to -4 degrees). 
* Add Astronomical dusk/dawn (-18 degrees).  
