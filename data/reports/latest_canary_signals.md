# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T09:07:25.874308+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.03` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.3087` n `240`; crypto_major avg `-0.4283` n `8`; equity avg `-0.0771` n `169`; fx avg `0.0109` n `6`; index avg `-0.005` n `27`; metal avg `-0.0026` n `21`; unknown avg `39.749` n `1249`
- 1h: commodity avg `0.0287` n `13`; crypto_alt avg `0.0573` n `240`; crypto_major avg `0.0902` n `8`; equity avg `0.0582` n `169`; fx avg `-0.0021` n `6`; index avg `0.0076` n `27`; metal avg `0.0185` n `21`; unknown avg `0.3727` n `1211`
- 4h: commodity avg `0.0578` n `13`; crypto_alt avg `-0.4427` n `240`; crypto_major avg `-0.1459` n `8`; equity avg `0.08` n `169`; fx avg `0.005` n `6`; index avg `0.0119` n `27`; metal avg `-0.0175` n `21`; unknown avg `2.7729` n `1192`
- 24h: commodity avg `-0.4725` n `13`; crypto_alt avg `-9.9162` n `240`; crypto_major avg `-9.4456` n `8`; equity avg `-0.9621` n `169`; fx avg `0.011` n `6`; index avg `-0.1008` n `27`; metal avg `1.0232` n `21`; unknown avg `1.5084` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
