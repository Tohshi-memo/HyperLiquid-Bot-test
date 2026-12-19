# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T22:07:43.600253+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0055` n `13`; crypto_alt avg `-0.0095` n `240`; crypto_major avg `-0.3133` n `8`; equity avg `-0.0707` n `170`; fx avg `0.0027` n `6`; index avg `-0.0036` n `27`; metal avg `-0.0112` n `21`; unknown avg `2.2762` n `1266`
- 1h: commodity avg `0.0127` n `13`; crypto_alt avg `0.4944` n `240`; crypto_major avg `0.1085` n `8`; equity avg `-0.04` n `170`; fx avg `0.0031` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0094` n `21`; unknown avg `0.2143` n `1266`
- 4h: commodity avg `0.0227` n `13`; crypto_alt avg `0.8076` n `240`; crypto_major avg `0.8963` n `8`; equity avg `0.0483` n `170`; fx avg `0.0128` n `6`; index avg `0.0058` n `27`; metal avg `0.0091` n `21`; unknown avg `189.4884` n `1110`
- 24h: commodity avg `-0.1068` n `13`; crypto_alt avg `1.6709` n `240`; crypto_major avg `1.9879` n `8`; equity avg `0.3831` n `170`; fx avg `0.0253` n `6`; index avg `0.0314` n `27`; metal avg `0.0087` n `21`; unknown avg `14.7792` n `945`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
