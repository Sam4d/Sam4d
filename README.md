# Samad Patel

I’m a Data Analyst at Onclusive with an M.A. in Economics. I build data pipelines and machine learning systems in Python and SQL. I’m especially interested in how to tell whether a model or workflow actually improves a decision.

At Onclusive, I helped the US team adopt an LLM-assisted verification workflow that saves over an hour a day. My independent projects explore similar questions about reliability, from the cost of a false decline to the way syndicated news can distort a trend.

## Selected projects

### [Payment fraud scoring and ledger reconciliation](https://github.com/Sam4d/payment-fraud-ledger-engine)

A card payment simulator weighs fraud losses against the cost of declining legitimate purchases. I use point-in-time features to prevent future data from leaking into training and an idempotent ledger to keep retried payments from posting twice.

[Model decisions](https://github.com/Sam4d/payment-fraud-ledger-engine#06-expected-monetary-loss-eml-decisioning--treeshap-reason-codes) · [Benchmarks](https://github.com/Sam4d/payment-fraud-ledger-engine#10-verified-test-bench--benchmark-results)

### [Media Intel Platform](https://github.com/Sam4d/media-intel-platform)

When multiple outlets carry the same wire story, raw article counts can exaggerate a spike in coverage. This pipeline filters syndicated copies and runs NLP models locally on a CPU to track sentiment toward individual people and companies.

[Architecture](https://github.com/Sam4d/media-intel-platform#02-system-architecture) · [Run locally](https://github.com/Sam4d/media-intel-platform#06-quickstart-and-running-the-full-stack)

### [Elasticsearch alerts for Slack](https://github.com/Sam4d/es-slack-alert-lambda)

An AWS Lambda function checks Elasticsearch every 15 minutes, groups threshold breaches into one Slack message, and flags unreachable clusters. It uses only the Python standard library.

[LinkedIn](https://www.linkedin.com/in/patelsamad/) · Navi Mumbai, India
