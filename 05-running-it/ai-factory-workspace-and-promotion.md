# AI factory workspace request and promotion checklist

> From *Secure AI at Work*, Chapter 9. Request a sandboxed workspace, record the data it may use, and take a result from the factory to production.

**Workspace request.** Builder \_\_\_ · team \_\_\_ · use owner \_\_\_ · idea in one sentence \_\_\_ · level: factory / cloud development environment / isolated machine · budget per month \_\_\_ · builder training done: yes / no · inventory entry made: yes / no · review date \_\_\_

**Data product.** Name \_\_\_ · data owner \_\_\_ · purpose \_\_\_ · retention \_\_\_ · who may read \_\_\_ · masked or synthetic: yes / no

**Promotion checklist.**

1. Promotion request filed through intake, with test results; cluster: A / B / C / D.
2. IT redeploys the same code through its pipeline into the landing zone for that cluster, with the deployment's own identity, vault and limits and no builder credentials. Only a cluster D app is rebuilt.
3. Baseline checked against the benchmark; cluster overlay in place.
4. Reviews done for the cluster (security, data owner, privacy, steering group). An agent starts read-only or as a proposer. Anything outside every cluster goes to the steering group as an exception.
5. Use owner, logging, budget and review date recorded in the inventory.
6. Fixes ship through the same pipeline; the factory version is kept for further work or retired with its data.
