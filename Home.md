Welcome to the MailChimpConnector wiki!

## Purpose
The purpose of the MailChimpConnector for ERPNext is to synchronise contacts to MailChimp to send out mailings and sync campaigns back to ERPNext.

## Notes
Sync speed: the MailChimp API is not the fastest. Typical sync speed is ~100 members per minute.

## Custom merge fields
MailChimpConnector also allows you to sync other custom fields to MailChimp. To achive this, add your merge field configuration. For example, to also sync the designation, add the field in MailChimp, then link the field in the merge fields

| Merge field | Contact field | Default |
|-------------|---------------|---------|
| DESIGN      | designation   | n/a     |

Note: the field must exist in ERPNext as a field of the Contact doctype.