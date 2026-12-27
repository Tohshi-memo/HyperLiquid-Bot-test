# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T01:52:31.387475+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `0.1203` n `240`; crypto_major avg `0.0368` n `8`; equity avg `0.0405` n `206`; fx avg `-0.0005` n `6`; index avg `0.0005` n `27`; metal avg `0.0017` n `21`; unknown avg `0.5798` n `1371`
- 1h: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.0378` n `240`; crypto_major avg `-0.0679` n `8`; equity avg `-0.015` n `206`; fx avg `-0.0039` n `6`; index avg `-0.0002` n `27`; metal avg `0.0016` n `21`; unknown avg `0.571` n `1345`
- 4h: commodity avg `-0.0441` n `13`; crypto_alt avg `0.0614` n `240`; crypto_major avg `-0.052` n `8`; equity avg `0.1142` n `206`; fx avg `-0.0245` n `6`; index avg `0.0025` n `27`; metal avg `0.0045` n `21`; unknown avg `-0.0116` n `1317`
- 24h: commodity avg `-0.0904` n `13`; crypto_alt avg `-1.5365` n `240`; crypto_major avg `-1.397` n `8`; equity avg `0.2974` n `203`; fx avg `-0.0149` n `6`; index avg `-0.0085` n `27`; metal avg `0.0051` n `21`; unknown avg `102.2169` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
