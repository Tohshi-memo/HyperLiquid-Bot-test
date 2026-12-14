# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T15:52:41.486296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0296` n `13`; crypto_alt avg `-0.0086` n `240`; crypto_major avg `-0.4196` n `8`; equity avg `-0.2174` n `169`; fx avg `-0.0111` n `6`; index avg `-0.0244` n `27`; metal avg `-0.1077` n `21`; unknown avg `0.1712` n `1279`
- 1h: commodity avg `-0.0468` n `13`; crypto_alt avg `-0.1514` n `240`; crypto_major avg `-0.1145` n `8`; equity avg `-0.8258` n `169`; fx avg `-0.0204` n `6`; index avg `-0.0585` n `27`; metal avg `-0.1985` n `21`; unknown avg `0.067` n `1263`
- 4h: commodity avg `-0.1243` n `13`; crypto_alt avg `-0.0497` n `240`; crypto_major avg `-0.0254` n `8`; equity avg `0.7082` n `169`; fx avg `-0.0736` n `6`; index avg `0.0642` n `27`; metal avg `-0.1959` n `21`; unknown avg `0.0782` n `1251`
- 24h: commodity avg `0.0316` n `13`; crypto_alt avg `-0.4618` n `240`; crypto_major avg `-0.8704` n `8`; equity avg `0.0706` n `169`; fx avg `-0.0952` n `6`; index avg `0.039` n `27`; metal avg `-0.7162` n `21`; unknown avg `1.2328` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
