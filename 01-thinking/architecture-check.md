# One-page architecture check

> From *Secure AI at Work*, Chapter 2. Check any AI system against the security principles before it goes live.

1. **People:** do managed devices warn or block sensitive data sent to unapproved AI services?
2. **Identity:** is every AI tool behind SSO and SCIM, and can users connect apps to company data without a request?
3. **Products:** for each approved assistant, who owns its settings and when were they last checked?
4. **Connections:** which connectors and MCP servers exist, who approved each, and do they pass a gateway?
5. **Data:** which data can each assistant reach, and is the most sensitive data excluded?
6. **Logs:** where do vendor, gateway and DLP logs go, and who looks at them?
7. **AI factory:** what can the sandbox reach, and how does a result reach production?
