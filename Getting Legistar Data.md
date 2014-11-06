# Instructions for getting Legistar data

Mesa’s data related to city council activity (meetings, agenda items, etc) is available through the [Legistar Application Programming Interface](http://webapi.legistar.com/) (API). The API has [documentation](http://webapi.legistar.com/Help) that explains what data is available.  

In the Legistar system, the client name for Mesa is “mesa”, so where the documentation says that bodies (entities like committees, for instance) can be retrieved by getting “/v1/{client}/Bodies”, the text “{client}” should be replaced with “mesa”.

As an example, to see committees in Mesa, visit this URL in your browser:
http://webapi.legistar.com/v1/mesa/Bodies

With this and similar data, you could, for example, build a tool that sends you a reminder on the day that a committee you care about is meeting.
