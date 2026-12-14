# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T22:07:26.373754+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0415` n `13`; crypto_alt avg `-0.1915` n `240`; crypto_major avg `-0.0044` n `8`; equity avg `0.0362` n `169`; fx avg `-0.0053` n `6`; index avg `-0.0026` n `27`; metal avg `0.0168` n `21`; unknown avg `-0.0017` n `1257`
- 1h: commodity avg `-0.0952` n `13`; crypto_alt avg `-0.0814` n `240`; crypto_major avg `0.2493` n `8`; equity avg `0.2927` n `169`; fx avg `-0.0117` n `6`; index avg `0.0486` n `27`; metal avg `0.015` n `21`; unknown avg `-0.2014` n `1237`
- 4h: commodity avg `-0.1261` n `13`; crypto_alt avg `-1.1638` n `240`; crypto_major avg `-0.4617` n `8`; equity avg `-0.2116` n `169`; fx avg `0.0148` n `6`; index avg `-0.0202` n `27`; metal avg `-0.0268` n `21`; unknown avg `-0.1257` n `1201`
- 24h: commodity avg `-0.2382` n `13`; crypto_alt avg `-2.2909` n `240`; crypto_major avg `-1.9611` n `8`; equity avg `-1.8952` n `169`; fx avg `-0.1416` n `6`; index avg `-0.167` n `27`; metal avg `-0.8822` n `21`; unknown avg `-0.1167` n `989`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
