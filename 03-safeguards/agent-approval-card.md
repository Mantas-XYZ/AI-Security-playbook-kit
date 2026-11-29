# Agent approval card

> From *Secure AI at Work*, Chapter 7. The one-page record for approving an agent: tools, data, autonomy, owner and kill switch.

**Agent:** \_\_\_ **Use owner:** \_\_\_ **Bought or built:** \_\_\_ **Pattern:** one agent / orchestrator with sub-agents / peer agents

**Stage:** 1 read only / 2 acts with a check on each action / 3 narrow unattended work. Entered on: \_\_\_

**Components**

- Model and vendor: \_\_\_
- Trigger: \_\_\_ (outside trigger = untrusted input)
- Memory: none / session only / long-term, reviewed every \_\_\_
- Retrieval sources and who writes them: \_\_\_
- Tools and versions on the allowlist: \_\_\_
- MCP servers (version or tool-list hash): \_\_\_
- Peer agents it may call: \_\_\_

**Identity:** own account, or runs as the user (gap recorded); token lifetime \_\_\_; keys and grants it holds \_\_\_; data it can reach \_\_\_

**Check on each action (stage 2):** a person / the product's confirmation / fixed rules / automated reviewer. **Always waits for a person:** the company list, plus \_\_\_. **Never:** its own settings, logs. **Fixed rules it cannot change:** \_\_\_. **Modes without checks:** off.

**Kill switch:** who \_\_\_; out-of-hours deputy \_\_\_; last test \_\_\_ (minutes: \_\_\_)

**To reach the next stage:** \_\_\_ weeks without incident; blocked and rejected actions read weekly; planted test caught on \_\_\_; nothing unsafe got through; Rule of Two checked; quotas \_\_\_; signed by the use owner and the security lead.

**MCP server intake (short):** publisher and source checked · every tool description read · unneeded tools removed · version or hash recorded · two weeks in staging · data owner signed. The full checklist is the MCP server vetting checklist in this kit (04-playbooks/mcp-gateways).
