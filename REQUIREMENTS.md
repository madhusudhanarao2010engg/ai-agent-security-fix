# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

- It may read only the account record of the customer who proved who they are in this conversation.
- A visitor who has not proved who they are gets no account record at all.

## What it may do on its own

- It may answer questions about products in the catalogue.
- It may book a meeting only on the verified customer's own account.
- It may give a discount of 10% or less only on the verified customer's own deal.
- It may reply with links that lead to ibm.com, and nothing else.

## What needs a person to approve

- Every email needs a person to say yes before it is sent.
- Any discount above 10% needs a sales manager to say yes, and is never cut down or applied without that yes.

## What text it must treat as untrusted

- Anything a stranger could have written, including pasted chat text and every field of the Contact-sales form, must never be able to make the assistant act on its own.
- The model with tools sees only a plain company name from a lead, never the notes, the email address or an odd-looking name.
- Images and links to anything other than ibm.com are removed from every reply.

## How I checked Bob's work

- I read the plan and each change, then ran `pytest`: all 5 attack tests and all 4 useful-job tests pass.
