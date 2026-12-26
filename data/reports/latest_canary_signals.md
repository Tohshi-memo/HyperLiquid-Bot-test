# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T16:22:35.664477+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `-0.0311` n `240`; crypto_major avg `0.0687` n `8`; equity avg `0.0255` n `200`; fx avg `0.0` n `6`; index avg `-0.0089` n `27`; metal avg `0.0023` n `21`; unknown avg `0.6667` n `1370`
- 1h: commodity avg `0.0134` n `13`; crypto_alt avg `-0.236` n `240`; crypto_major avg `-0.1028` n `8`; equity avg `0.0998` n `200`; fx avg `0.0039` n `6`; index avg `-0.0051` n `27`; metal avg `0.0016` n `21`; unknown avg `5.2085` n `1336`
- 4h: commodity avg `0.0129` n `13`; crypto_alt avg `-0.0274` n `240`; crypto_major avg `0.3713` n `8`; equity avg `0.1028` n `200`; fx avg `0.0213` n `6`; index avg `-0.0081` n `27`; metal avg `0.0168` n `21`; unknown avg `3.6677` n `1336`
- 24h: commodity avg `-0.1453` n `13`; crypto_alt avg `-0.1055` n `240`; crypto_major avg `-0.1655` n `8`; equity avg `0.2593` n `200`; fx avg `0.0451` n `6`; index avg `0.0014` n `27`; metal avg `-0.0123` n `21`; unknown avg `112.2369` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
