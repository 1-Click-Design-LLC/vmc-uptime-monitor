# VMC uptime monitor

Every 10 minutes GitHub checks the public front pages of VMC / MY TOP ARTS:
platform, Meet, mytoparts.com, v2, AR, the API, and the email, payment and meet-server services.
It also checks each TLS certificate (it warns at less than 14 days).

When a check fails 3 times in a row (20 s apart), an issue titled `DOWN: <site>` opens.
The issue closes by itself when the site recovers.
To get the alerts by email or on the GitHub mobile app, click **Watch → All activity** on this repository.

Only plain GET requests to public home pages are sent. There are no secrets.
