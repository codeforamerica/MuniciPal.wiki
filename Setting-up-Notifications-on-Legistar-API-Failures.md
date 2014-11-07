We recommend using Papertrail to tail logs for the error term "connection failed" This error is logged when the Legistar API fails repeatedly for an HTTP request, for example, here:

https://github.com/codeforamerica/MuniciPal/blob/master/lib/legistar.rb#L149

For more on how to set up Papertrail alerts:

http://help.papertrailapp.com/kb/how-it-works/alerts/