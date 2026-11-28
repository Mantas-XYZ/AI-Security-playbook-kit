# MCP server vetting checklist

> From *Secure AI at Work*, Chapters 7 and 14. Run this before an MCP server goes on the company registry, and again whenever its version or tool-list hash changes. Checked on 28 November 2026.

**Server:** ___ **Requested by:** ___ **Use:** ___ **Date:** ___

1. **Source** · Security lead

   - Who publishes it? Prefer, in order: the system vendor's own remote server; a server you build or build from source; a community server.
   - Is the name a lookalike of a vendor's server? Check the publisher, the repository and the package name.
   - Can the code and signature be checked? Record the exact version or package and its checksum.
   - Who hosts it? Avoid third-party hosting platforms that run other people's servers unless you have checked who can reach the servers and the keys you send.
   - **Done when** source, version and host are recorded.

2. **Tools** · Security lead

   - Read every tool description in full, including parameters. Look for instructions to the model, references to other tools, files or keys, and anything the description doesn't need.
   - Mark the tools that write, send, delete or pay.
   - Remove the tools the use doesn't need.
   - Record a hash of the tool list the server returns.
   - **Done when** the allowed tools and the hash are in the registry entry.

3. **Sign-in and tokens** · IT lead

   - Remote: does the server accept only tokens issued for itself, and get its own token for each downstream service? Does it ask for minimal scopes?
   - Does each user sign in, or does everyone share one key? A shared key only for read-only data every user may see.
   - Local: which credentials does it take from the environment, and can they be narrowed?
   - **Done when** the sign-in model is recorded and no broad shared key is in use.

4. **Data** · Data owner

   - Which systems and data does it reach? Is any of it regulated or client data?
   - Does the data owner accept the use and the allowed tools?
   - **Done when** the data owner has signed.

5. **Try it** · IT lead

   - Run it in the AI factory or a container with limited files and network, with test data, for a two-week probation, read-only first.
   - Watch the logs for unexpected calls, network destinations and errors.
   - **Done when** two weeks pass without an incident.

6. **Approve and list** · Security lead and data owner

   - Both sign. The server goes on the registry with where it may run.
   - Write tools that send or delete wait for a person in the client.
   - **Done when** the gateway or client allow list includes it.

7. **Re-check on change** · IT lead

   - A new version or a changed tool-list hash sends it back to step 1.
   - **Done when** the daily hash check is in place for this server.

**Outcome:** approved for production / approved for the AI factory only / exception until ___ / rejected. **Signed:** security lead ___ data owner ___
