# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T04:07:28.025966+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.49` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0485` n `13`; crypto_alt avg `-0.1184` n `240`; crypto_major avg `0.0104` n `8`; equity avg `-0.0658` n `206`; fx avg `-0.0168` n `6`; index avg `-0.003` n `27`; metal avg `0.0268` n `21`; unknown avg `0.3958` n `1360`
- 1h: commodity avg `-0.0608` n `13`; crypto_alt avg `0.3508` n `240`; crypto_major avg `0.3581` n `8`; equity avg `0.1073` n `206`; fx avg `-0.0247` n `6`; index avg `0.0014` n `27`; metal avg `0.1089` n `21`; unknown avg `0.7698` n `1360`
- 4h: commodity avg `0.1668` n `13`; crypto_alt avg `0.8524` n `240`; crypto_major avg `0.3963` n `8`; equity avg `0.2398` n `206`; fx avg `-0.0489` n `6`; index avg `0.014` n `27`; metal avg `0.2427` n `21`; unknown avg `-0.0042` n `1356`
- 24h: commodity avg `-0.3628` n `13`; crypto_alt avg `0.7352` n `240`; crypto_major avg `0.575` n `8`; equity avg `0.4194` n `206`; fx avg `0.0062` n `6`; index avg `0.0892` n `27`; metal avg `0.3404` n `21`; unknown avg `3.3004` n `938`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1273`, n `669`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.12`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1159`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1122`, n `669`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1007`, n `669`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0992`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0991`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0978`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0902`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0837`, n `669`, weak_sample_signal
