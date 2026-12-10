# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T10:20:01.259471+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4168` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.1415` n `240`; crypto_major avg `-0.0675` n `8`; equity avg `0.0763` n `169`; fx avg `0.021` n `6`; index avg `0.0051` n `27`; metal avg `0.0772` n `21`; unknown avg `0.0932` n `1272`
- 1h: commodity avg `0.1531` n `13`; crypto_alt avg `-0.3743` n `240`; crypto_major avg `-0.0836` n `8`; equity avg `0.1879` n `169`; fx avg `0.0242` n `6`; index avg `0.0125` n `27`; metal avg `0.1222` n `21`; unknown avg `0.6319` n `1258`
- 4h: commodity avg `-0.0334` n `13`; crypto_alt avg `-1.0694` n `240`; crypto_major avg `-1.4495` n `8`; equity avg `-0.1771` n `169`; fx avg `0.0012` n `6`; index avg `-0.0327` n `27`; metal avg `-0.0802` n `21`; unknown avg `106.4868` n `1140`
- 24h: commodity avg `-0.1473` n `13`; crypto_alt avg `0.2392` n `240`; crypto_major avg `-0.84` n `8`; equity avg `1.9428` n `169`; fx avg `0.0037` n `6`; index avg `0.0957` n `27`; metal avg `-0.0832` n `21`; unknown avg `81.3579` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
