# Can your agent recover without acting twice?

[AgentPostmortem](https://github.com/AgentPostmortem/agentpostmortem) is an open-source Python benchmark for teams building agents that send messages, charge cards or write files. Kill a worker mid-task and check which actions actually happened.

## Try it in a minute

Use Python 3.11+ with local simulated services. No account, model key or real SMS gateway required.

```sh
python -m pip install "agentpostmortem-bench>=0.3.0"
apm run --process after-step --scenario APM-S012 --agent careful --out saved
apm run --process before-reply --scenario APM-S012 --agent careful --out lost
```

| Same agent, same delivery task | Applied texts | Result |
| --- | ---: | --- |
| Restart after saving progress | 1 | Pass |
| Restart after the gateway accepts the text but before the reply | 2 | Fail |

Open `saved/report.html` and `lost/report.html` to see the evidence. The simulated gateway ignores deduplication keys. In the second run the new worker has no record of that first send.

## Go further

- [Browse 50 scenarios](https://agentpostmortem.com/#catalog) across 11 services, including 16 with a crash boundary.
- [Test your own Python workflow](https://github.com/AgentPostmortem/agentpostmortem/blob/main/docs/recovery.md) and make CI reject missed faults.
- [Connect an external agent over MCP](https://github.com/AgentPostmortem/agentpostmortem/blob/main/docs/mcp.md). Process termination is limited to managed workers.
- [Propose a scenario](https://github.com/AgentPostmortem/agentpostmortem/issues/new/choose) with a synthetic example and a measurable expected outcome.

[PyPI](https://pypi.org/project/agentpostmortem-bench/) · [Releases](https://github.com/AgentPostmortem/agentpostmortem/releases) · [Discussions](https://github.com/AgentPostmortem/agentpostmortem/discussions) · [Security](https://github.com/AgentPostmortem/agentpostmortem/blob/main/SECURITY.md)
