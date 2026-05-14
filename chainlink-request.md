# Chainlink Data Streams Access Request Draft

Hi Chainlink team,

I am requesting access to Chainlink Data Streams API for a read-only market data research project.

Project:
Qianbao Market Research is focused on Polymarket crypto prediction market data, wallet behavior analysis, and oracle settlement-source verification.

Website:
[Replace with GitHub Pages URL after publishing]

Use case:
I am researching Polymarket crypto Up/Down markets, especially BTC/USD, ETH/USD, SOL/USD, and DOGE/USD 5-minute and 15-minute markets. These markets may reference Chainlink Data Streams as their official resolution source. I need to retrieve Chainlink reports to align market start/end window prices and verify official Up/Down outcomes.

Requirements:
- REST API access to Chainlink Data Streams
- API_KEY and API_SECRET
- Mainnet crypto Data Streams access
- Feed IDs for BTC/USD, ETH/USD, SOL/USD, and DOGE/USD
- Ability to fetch latest reports
- Ideally, ability to fetch historical or timestamp-nearest reports for specific market windows
- Documentation for report fields and timestamp alignment

Questions:
1. Can Data Streams reports be fetched by timestamp or queried around a specific timestamp?
2. For crypto v3 reports, should settlement-style applications use `price`, `bid`, `ask`, or another field?
3. Which timestamp should be used for window alignment: `observationsTimestamp`, `validFromTimestamp`, or another field?
4. Are BTC/USD, ETH/USD, SOL/USD, and DOGE/USD available on mainnet Data Streams?
5. Are there rate limits or usage guidelines for research-grade polling?

Safety and scope:
This is a research-only, read-only integration. No custody, no order execution, no public trading service, and no smart contract deployment are required at this stage.

Thanks.
