# Main help page

## The purpose of the app

There are a few main ideas that gave life to this app:
* To easily be able to schedule things that should happen in your Homey system. 
* To avoid having MANY different flows with different times as triggers jut because you want something to several times every day.
* To avoid having even more or unnecessarily complex flows if you want different behaviour on different days of the week.
* Having a uniform way to setup scheduled events no matter if it is based on fixed time or solar events.

## Overall function of the app

In the app you setup rules of when different things shall happen. 

The meaning of "when" in this context is two things. When to trigger flows, and to change values of tags.

The meaning of "different things" in this context is: what should happen in the flows. This is controlled by how the flows are setup AND the values ot the tags mentioned in the row above this.  

## Structure of settings

Below is an overview of the structure of a schedule as defined in the app. The app can contain many schedules.

Schedule
 |
 |- Contains tag definitions (zero or more)
 | 
 -- Contains schedule events (zero or more)
     |
     -- Contains tag setters (zero or more from tag definitions above) 

So a schedule can contain tag definitions (more on that soon) and schedule events. Each schedule event represents a time in the schedule. This time can be fixed or based on solar events (sunset, sunrise and so on). A schedule event also has info on what day of the week it is active. That can be everyting from zero days (which doesn't really make sense) to all seven days per week in every combination you want.

The tag definitions in the schedule is simply a way to communicate with the "outside world" and make it possible to control flows. You define tags with a type (boolean, numeric or string) and give them a meaningful name.

After setting up tag definitions in the schedule, they can be added in the schedule events. When a schedule event is created all the tags defined in that schedule is automagically added to the schedule event. For every tag in the schedule event you set a value. This value (or these values if multiple tags are used) will be set by the app when the schedule event triggers.

## Scenarios and examples
### Scenario 1
**Turn lamp or other on/off device on/off at regular times, in this scenario turn on at 19:00 and turn off at 07:00 every day.**
Solution: 
1. Create a new schedule, call it "Weekly night lights on" for example. 
1. Add a **tag** to **tag definitions** of type boolean, call it "On". 
1. Add A new **schedule event**. Edit it and set the time to 19:00. Click Close.
1. Set tag value to true. 
1. Repeat the process for a new **schedule event**, but set the time to 07:00 and the tag value to false.
1. Create a flow with "when card" Advanced Scheduler -> Schedule triggered. Select "Weekly night lights on" in the card.
1. Add an if-card of type "Logic is true/yes" (unsure about the English translation). Browse for the tag/tag called "Weekly night on - On".
1. Add a Then-card that does what you want to turn the light on, and an Else-card to turn off.
This can all seem excessive, it could be accomplished with two simple flows, but the power of the app will be shown in the comming scenarios.

### Scenario 2
**Turn lamp or other on/off device on/off at solar triggered times (with offsets if desired), in this scenario turn on at sunset and turn off at sunrise every day.**

Solution: 

Open app settings and then Advanced Scheduler. 

Expand the Schedule created in scenario 1. Click the edit button for both ScheduleItems, update trigger time to solar sunset/sunrise. Add offset if desired.

This can all seem excessive, it could be accomplished with two flows using the Sun Event app, but the power of the app will be shown in the comming scenarios.


Scenario 3: Turn lamp or other on/off device on/off at solar triggered times (with offsets of desired) and have it turned off during part of the night, in this scenario turn on 
at sunset and turn off at sunrise every day. Also have turned off between 23:00 and 05:00. 

Solution: 

Open app settings and then Advanced Scheduler. 

Expand the Schedule created in scenario 1 and 2. Add two new ScheduleItems. Set trigger time to 23:00 and 05:00 respectively. Set tagsetter value to false/true respectively.

This can all seem excessive, it could be accomplished with two flows using the Sun Event app, but the power of the app will be shown in the comming scenarios.


Scenario 4: Turn lamp or other on/off device on/off at regular times, different times for different days of week. 

Open app settings and then Advanced Scheduler. 

Create a new schedule, call it "Lights on during breakfast" for example. 

Add a tag of type boolean, call it "On". 

Add A new ScheduleItem. Edit it and set the time to 06:00. Select weekdays (mo-fr) in the selection dropdown. Click Close. Back at the main UI set the value to true. 

Add A new ScheduleItem. Edit it and set the time to 07:00. Select weekdays (mo-fr) in the selection dropdown. Click Close. Back at the main UI set the value to false. 

Add A new ScheduleItem. Edit it and set the time to 09:00. Select weekends (sa, su) in the selection dropdown. Click Close. Back at the main UI set the value to true. 

Add A new ScheduleItem. Edit it and set the time to 10:00. Select weekends (sa, su) in the selection dropdown. Click Close. Back at the main UI set the value to false. 

Now create a flow with trigger card Advanced Schedule. Select "Lights on during breakfast" in the card.

Add a When-cards of type "Logic is true/yes" (don't know the English translation). Browse for the tag called "Lights on during breakfast - On".

Add one or more Then-card that does what you want when to turn the light on, and one or more Else-card to turn off.


Scenario 5, alternative 1: Turn lamp or other on/off device on/off at regular times AND dim dimmable device at the same time, different times for different days of week. 

Open app settings and then Advanced Scheduler. 

Open schedule created in scenario 4, 

Add a tag of type number, call it "Dimval". 

For all ScheduleItems created in scenario 4, add tagsetter "Dimval" for all of them and set desired dim values (by now you should know how to do that)

Go back to flow created in scenario 4.

Add one or more Then-card for dimming lights, and one or more Else-card to dimming as well.

Call the flow for example "Lights on during breakfast".

The drawback of this is that you need two action cards for dimming as we have "Then/Else" logic.


Scenario 5, alternative 2: Turn lamp or other on/off device on/off at regular times AND dim dimmable device at the same time, different times for different days of week. 

Open app settings and then Advanced Scheduler. 

Open schedule created in scenario 4, 

Repeat alternative 1 until it is time for the flow part.

Now create a flow with trigger card Advanced Schedule. Select "Lights on during breakfast" in the card.

Call the flow for example "Lights dim during breakfast".

Add one or more Then-cards that dims devices. Select a tag as the value to dim to. 

The drawback of this is that you need an additional flow for dimabale devices, but you only need one action card in the flow, as opposed to two needed cards in alternative 1.


As you see, you can create VERY complex schedules easily with this app, without the need of complex flows.


## Details



