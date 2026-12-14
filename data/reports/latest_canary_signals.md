# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T09:37:27.121684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0668` n `13`; crypto_alt avg `-0.0356` n `240`; crypto_major avg `-0.278` n `8`; equity avg `-0.1527` n `169`; fx avg `0.0044` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0083` n `21`; unknown avg `0.1803` n `1275`
- 1h: commodity avg `-0.1097` n `13`; crypto_alt avg `-0.093` n `240`; crypto_major avg `-0.242` n `8`; equity avg `-0.0032` n `169`; fx avg `0.0116` n `6`; index avg `-0.0009` n `27`; metal avg `0.0356` n `21`; unknown avg `202.0937` n `1171`
- 4h: commodity avg `-0.1477` n `13`; crypto_alt avg `-0.5666` n `240`; crypto_major avg `-0.6083` n `8`; equity avg `0.4258` n `169`; fx avg `0.027` n `6`; index avg `0.0241` n `27`; metal avg `-0.2153` n `21`; unknown avg `226.4235` n `1045`
- 24h: commodity avg `0.1154` n `13`; crypto_alt avg `-0.6662` n `240`; crypto_major avg `-1.5851` n `8`; equity avg `-0.8479` n `169`; fx avg `0.0138` n `6`; index avg `-0.0537` n `27`; metal avg `-0.544` n `21`; unknown avg `0.1627` n `984`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1648`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
