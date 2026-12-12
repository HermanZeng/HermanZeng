# Heming Zeng

**Distributed storage & AI infrastructure** · Senior Software Engineer at Alibaba Cloud

I build object storage systems on the OSS team. My work covers metadata analytics, distributed metering, and write quotas for AI agent sandboxes. I’m currently exploring KV cache placement and reuse in LLM inference.

[Personal website ↗](https://hermanzeng.github.io/) &nbsp; · &nbsp; [Research](https://hermanzeng.github.io/#research) &nbsp; · &nbsp; [Merged contributions](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3AHermanZeng+is%3Amerged)

### Selected work in OpenClaw

- **Gateway responsiveness** · Moved [large transcript archives](https://github.com/openclaw/openclaw/pull/112424) and [cleanup](https://github.com/openclaw/openclaw/pull/126035) off the event loop. In a [maintainer’s 200,000-row test](https://github.com/openclaw/openclaw/pull/126035#issuecomment-5525744431), the maximum heartbeat gap dropped from about 805 ms to 47.64 ms.
- **Queue fairness** · [Changed how queues share capacity](https://github.com/openclaw/openclaw/pull/122764) so busy lanes can’t starve older work.
- **Model reliability** · [Added retries for interrupted streams](https://github.com/openclaw/openclaw/pull/127338) even when the model has already produced partial output.

### Systems research

[FAGR: An Efficient File-aware Graph Recovery Scheme for Erasure Coded Cloud Storage Systems](https://doi.org/10.1109/ICCD50377.2020.00033)  
IEEE ICCD 2020 · **Best Paper, Computer Systems track**

Co-inventor of [a distributed transaction processing method](https://patents.google.com/patent/CN115617465B/en) · CN115617465B
