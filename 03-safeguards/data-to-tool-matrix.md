# Data-to-tool matrix and approval gates

> From *Secure AI at Work*, Chapter 6. Which data classes may go into which AI tools, and the gates a tool passes to be approved.

**Our data classes.** Public · Internal · Confidential · Restricted (examples for each: ___). Passwords, keys and other secrets: never, in any tool.

| | Personal account | Approved | Approved, marked confidential | AI factory | App for a named use |
|---|---|---|---|---|---|
| Public | Public material only, nothing about us | Yes | Yes | Yes | Yes |
| Internal | No: use an approved tool | Yes | Yes | Yes | Yes |
| Confidential | No | No: ask for a marked tool | Yes | Approved source or test data | Yes |
| Restricted | No | No | No: excluded by DLP | No: test data only | Standard review, ZDR where offered |

Personal data: only for a use that passed the privacy check.

**Approval gates for each tool** (owner, evidence, date checked):

1. Contract (privacy): DPA signed and filed; days to object to a new sub-processor: ___.
2. No training (IT lead): off for the whole tenant; feedback sharing off or covered.
3. Retention (IT lead): ___ days, or vendor default ___ accepted by the security lead.
4. Location (privacy): prompts, chats, files and inference each placed; region ___; transfers covered in the DPA; features outside it turned off.
5. Accounts (IT lead): single sign-on, password login off; SCIM tested with a test user.

Marked for: Public / Internal / Confidential / Restricted (named uses: \_\_\_). Next review: \_\_\_.
