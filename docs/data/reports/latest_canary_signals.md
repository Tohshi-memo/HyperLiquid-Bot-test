# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T22:22:33.180640+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.3509` n `13`; crypto_alt avg `0.073` n `240`; crypto_major avg `0.0687` n `8`; equity avg `-0.033` n `196`; fx avg `0.0086` n `6`; index avg `0.0086` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.0813` n `1368`
- 1h: commodity avg `0.0656` n `13`; crypto_alt avg `0.4251` n `240`; crypto_major avg `0.6161` n `8`; equity avg `0.1072` n `196`; fx avg `-0.0057` n `6`; index avg `0.0346` n `27`; metal avg `0.0348` n `21`; unknown avg `1.4462` n `1332`
- 4h: commodity avg `0.0951` n `13`; crypto_alt avg `0.5652` n `240`; crypto_major avg `0.505` n `8`; equity avg `1.0427` n `196`; fx avg `-0.0023` n `6`; index avg `0.1343` n `27`; metal avg `0.1866` n `21`; unknown avg `1.2632` n `1164`
- 24h: commodity avg `-0.7417` n `13`; crypto_alt avg `-1.5921` n `240`; crypto_major avg `-2.6467` n `8`; equity avg `1.4057` n `196`; fx avg `-0.064` n `6`; index avg `0.1948` n `27`; metal avg `0.3355` n `21`; unknown avg `2.2058` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
