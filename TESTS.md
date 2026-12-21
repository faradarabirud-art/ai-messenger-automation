# Acceptance checklist

Use test accounts and a private test inbox. These are expected results.

| Input or event | Expected behaviour |
| --- | --- |
| First message from a new sender | Empty memory allows a reply |
| Canada te IELTS koto lage? | Bengali answer grounded in the sheet |
| masters then business | Retains both details |
| canada ki spouse niye jawa jay | No automatic transfer. Offer help if reference is insufficient |
| কাউন্সেলরের সাথে কথা বলতে চাই | One acknowledgement, paused flag, Pending row and staff alert |
| Further message during pause | No AI response |
| Different sender during pause | Independent conversation |
| Staff resets flag to false | Next message receives a reply |
| Empty or malformed answer | No internal code reaches Messenger |
| Notification failure | Staff can identify and recover the paused request |
