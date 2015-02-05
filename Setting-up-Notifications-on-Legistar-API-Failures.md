We recommend using Papertrail to tail logs for the error term "connection failed" This error is logged when the Legistar API fails repeatedly for an HTTP request, for example, in [lib/legistar.rb](https://github.com/codeforamerica/MuniciPal/blob/ad977e35c35a5b2530a22eb8f080433501181f57/lib/legistar.rb#L163).

For more on how to set up Papertrail alerts:

http://help.papertrailapp.com/kb/how-it-works/alerts/