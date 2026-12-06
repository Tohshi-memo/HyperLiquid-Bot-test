# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T07:37:26.747098+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `0.29` n `240`; crypto_major avg `0.6633` n `8`; equity avg `0.1096` n `169`; fx avg `0.0013` n `6`; index avg `0.0155` n `27`; metal avg `0.0076` n `21`; unknown avg `0.3861` n `1271`
- 1h: commodity avg `-0.0093` n `13`; crypto_alt avg `0.6671` n `240`; crypto_major avg `0.6202` n `8`; equity avg `0.1418` n `169`; fx avg `0.001` n `6`; index avg `0.0145` n `27`; metal avg `0.0098` n `21`; unknown avg `-0.3643` n `1257`
- 4h: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.3337` n `240`; crypto_major avg `-0.572` n `8`; equity avg `-0.07` n `169`; fx avg `0.0104` n `6`; index avg `-0.0095` n `27`; metal avg `0.0112` n `21`; unknown avg `10.6636` n `1215`
- 24h: commodity avg `0.0455` n `13`; crypto_alt avg `-0.136` n `240`; crypto_major avg `-0.2655` n `8`; equity avg `-0.126` n `169`; fx avg `0.0528` n `6`; index avg `-0.0862` n `27`; metal avg `-0.0015` n `21`; unknown avg `252.1543` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
