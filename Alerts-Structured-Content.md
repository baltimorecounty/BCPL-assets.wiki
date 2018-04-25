## Update Populator

Populator: BCPL_Alert_Types
Content:
- Emergency/Weather: Systemwide, emergency-systemwide
- Emergency/Weather: Branch, emergency-branch
- Holiday Closing, holiday-closing
- Website Downtime, website-downtime
- Long-Term Branch Closure, long-term-branch-closure

Delimiter: comma

## Update Content

Remove all alerts

## Update "BCPL Alerts" SC module

1. Remove the "emergency" and "show in bar" yes/no fields.
1. Add a new field called "Alert Type" after description, of type populator, using BCPL_Alert_Types 
1. Verify the field order is { Description, Alert Type, Start Date, End Date, Other Description }

## Restore Alerts

Add your original alert (if there is one) back in.