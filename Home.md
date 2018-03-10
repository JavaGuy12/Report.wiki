# Report
Report players. Handle justice.

I apologize for the messy formatting. Markdown is weird like that.

## Commands:
  _/report <player> <reason>_ - The main command of Report. Multi-word reasons are supported.
  _/listreports_ - List all of the reports. 
  _/clearreports_ - Clear those reports.

## Permissions:
  _report.report_ - Required to use the main /report command.
  _report.notify_ - Required to see the report notification message.
  _report.reportlist_ - Required to use /listreports.
  _report.reportsclear_ - Required to use /clearreports.

## Config:
  Color codes _are_ supported.
  ### Placeholders:
     %reporter% - Gets the player who submitted the report.
     %reported% - Gets the player who was reported.
     %reason% - Gets the report reason.