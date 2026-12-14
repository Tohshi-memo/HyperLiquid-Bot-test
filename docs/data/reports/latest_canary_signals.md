# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T10:52:32.870031+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0377` n `13`; crypto_alt avg `0.0678` n `240`; crypto_major avg `-0.0134` n `8`; equity avg `0.167` n `169`; fx avg `0.0014` n `6`; index avg `0.0183` n `27`; metal avg `0.0743` n `21`; unknown avg `0.0187` n `1277`
- 1h: commodity avg `0.0828` n `13`; crypto_alt avg `-0.1576` n `240`; crypto_major avg `0.077` n `8`; equity avg `-0.4215` n `169`; fx avg `0.0177` n `6`; index avg `-0.0459` n `27`; metal avg `-0.0408` n `21`; unknown avg `3.2699` n `1263`
- 4h: commodity avg `0.0021` n `13`; crypto_alt avg `-0.7731` n `240`; crypto_major avg `-1.0123` n `8`; equity avg `-0.5217` n `169`; fx avg `0.0616` n `6`; index avg `-0.0539` n `27`; metal avg `-0.3137` n `21`; unknown avg `190.0474` n `1061`
- 24h: commodity avg `0.2645` n `13`; crypto_alt avg `-0.4443` n `240`; crypto_major avg `-0.6255` n `8`; equity avg `-1.0205` n `169`; fx avg `0.0392` n `6`; index avg `-0.0753` n `27`; metal avg `-0.6147` n `21`; unknown avg `0.1886` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1704`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
