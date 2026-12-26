# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T21:07:33.767184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0262` n `13`; crypto_alt avg `-0.1144` n `240`; crypto_major avg `-0.0467` n `8`; equity avg `-0.0461` n `206`; fx avg `-0.0029` n `6`; index avg `-0.0021` n `27`; metal avg `0.0006` n `21`; unknown avg `-0.1271` n `1271`
- 1h: commodity avg `-0.0342` n `13`; crypto_alt avg `-0.2172` n `240`; crypto_major avg `-0.0958` n `8`; equity avg `0.1265` n `206`; fx avg `-0.0073` n `6`; index avg `-0.0025` n `27`; metal avg `0.0048` n `21`; unknown avg `-0.0857` n `1263`
- 4h: commodity avg `0.0149` n `13`; crypto_alt avg `-0.0781` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `0.2342` n `206`; fx avg `-0.0125` n `6`; index avg `0.0034` n `27`; metal avg `-0.0084` n `21`; unknown avg `5.6932` n `1209`
- 24h: commodity avg `-0.1016` n `13`; crypto_alt avg `-0.3999` n `240`; crypto_major avg `-0.3236` n `8`; equity avg `0.1179` n `203`; fx avg `0.0462` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0167` n `21`; unknown avg `110.8964` n `1043`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
