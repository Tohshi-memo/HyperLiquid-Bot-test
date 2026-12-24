# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T05:22:28.105354+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0313` n `13`; crypto_alt avg `0.1923` n `240`; crypto_major avg `0.2031` n `8`; equity avg `0.2388` n `196`; fx avg `0.0064` n `6`; index avg `0.0344` n `27`; metal avg `0.0211` n `21`; unknown avg `4.8368` n `1362`
- 1h: commodity avg `0.024` n `13`; crypto_alt avg `0.0537` n `240`; crypto_major avg `0.2094` n `8`; equity avg `0.1203` n `196`; fx avg `-0.0235` n `6`; index avg `0.0171` n `27`; metal avg `0.0464` n `21`; unknown avg `1.5398` n `1334`
- 4h: commodity avg `-0.0963` n `13`; crypto_alt avg `-0.0975` n `240`; crypto_major avg `0.4369` n `8`; equity avg `0.183` n `196`; fx avg `0.0262` n `6`; index avg `0.0161` n `27`; metal avg `0.3639` n `21`; unknown avg `0.4201` n `1318`
- 24h: commodity avg `-0.6684` n `13`; crypto_alt avg `1.2066` n `240`; crypto_major avg `1.5633` n `8`; equity avg `2.0421` n `196`; fx avg `-0.0085` n `6`; index avg `0.1786` n `27`; metal avg `0.8132` n `21`; unknown avg `4.4196` n `1082`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
