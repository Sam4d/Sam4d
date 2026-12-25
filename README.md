# Samad Patel

I’m a Data Analyst at Onclusive in Navi Mumbai, India, with an M.A. in Economics. I use Python and SQL to build data pipelines and evaluate decisions. My projects ask what a prediction costs, where the data came from and what happens when a system fails.

![Payments → News coverage → Monitoring](docs/workflow.svg)

## Selected projects

### [Payment fraud scoring and ledger reconciliation](https://github.com/Sam4d/payment-fraud-ledger-engine)

I compared a fixed fraud threshold with a policy that accounts for the purchase amount. Across 99,691 simulated payments, modeled loss fell from **$2,046 to $545**. The ledger also checks that replaying a payment does not post it twice.

[Try a $100 payment](https://github.com/Sam4d/payment-fraud-ledger-engine#run-locally) · [Review the results](https://github.com/Sam4d/payment-fraud-ledger-engine#results) · [Read the tests](https://github.com/Sam4d/payment-fraud-ledger-engine/tree/main/tests)

### [Media Intel Platform](https://github.com/Sam4d/media-intel-platform)

A surge in news coverage could be a single wire story repeated across outlets. I built a pipeline that checks URLs and article text for duplicates, then uses local language models to identify who each article discusses and how.

[Try the duplicate checks](https://github.com/Sam4d/media-intel-platform#run-locally) · [Explore the pipeline](https://github.com/Sam4d/media-intel-platform#how-it-works)

### [Elasticsearch alerts for Slack](https://github.com/Sam4d/es-slack-alert-lambda)

I built a scheduled AWS Lambda function that groups CPU, memory and disk warnings into one message. It uses the Python standard library and includes offline tests that simulate network responses.

[Run the tests](https://github.com/Sam4d/es-slack-alert-lambda#run-locally) · [Read the handler](https://github.com/Sam4d/es-slack-alert-lambda/blob/main/lambda_function.py)

## More work

- [Penny Pilot](https://github.com/Sam4d/PennyPilot) teaches budgeting through multilingual exercises that work offline.
- [PageTrace](https://github.com/Sam4d/Manifest) helps developers understand a saved website before a rebuild.
- [Juriscan](https://github.com/Sam4d/Juriscan) explains the evidence behind local code review findings.

[Connect on LinkedIn](https://www.linkedin.com/in/patelsamad/)
