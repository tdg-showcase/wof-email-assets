# WOF email image hosting
Public images referenced by WOF Salesforce emails.

## lib/
Every picture the WOF Email Builder's templates, icons and graphics can put in an email, named by the first 16 hex characters of its SHA-256 hash. The builder's Send Through Salesforce export links to these, so the paste-ready email needs no uploads. Sent emails load these files: never rename or delete them. To add new builder images, add files here under the same naming rule.
