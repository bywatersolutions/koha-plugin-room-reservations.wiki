Once one or more rooms/spaces have been configured, patrons can reserve them from the OPAC. The default instructions indicate the URL to access the plugin's booking calendar is `<OPAC url>/booking` though this can be customized during the Apache entry step of the README.

![OPAC calendar](http://i66.tinypic.com/15vs4g.jpg)

Patrons start by clicking the **Book a Room** button.

_NOTE_: If the calendar doesn't show up and a 400 or 500 error is displayed, refer to the bottom of the README for Apache troubleshooting tips. If you are still unable to solve your problem, please [file an issue here](https://github.com/ldjamison/koha-plugin-room-reservations/issues).

On the search screen, patrons can select their desired parameters including start/end time desired, maximum room/space capacity, and equipment/features.

![Availability Search](http://i68.tinypic.com/mujx2c.jpg)

By default, the date range and time range selections are unrestricted. To learn how to restrict by maximum future date and maximum time per booking please refer to the appropriate page (in progress).

![Availability Search filled](http://i65.tinypic.com/2ah8k8i.jpg)

Once all selections have been made, click **Check Room Availability**.

The availability results will be displayed showing any available rooms based on the submitted criteria.

![Availability Search results](http://i68.tinypic.com/a4u5vp.jpg)

If there are no rooms available that match your criteria, a message will instruct to try searching again.

Select the desired room and click the **Select Room** button.

![Confirmation screen](http://i64.tinypic.com/21esp5t.jpg)

The confirmation screen displays all of the booking information for the patron's request. If the **_KohaAdminEmailAddress_** System Preference is enabled, then the checkbox will appear allowing for an email confirmation of the booking. Otherwise, the patron would need to print it.

Clicking **Confirm** proceeds to schedule the booking while clicking the **Start over** button returns the patron to the Availability Search.