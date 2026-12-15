# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T11:37:25.527836+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.9864` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.6753` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `0.2366` n `240`; crypto_major avg `0.3177` n `8`; equity avg `0.1214` n `169`; fx avg `0.0002` n `6`; index avg `0.0279` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.3399` n `1278`
- 1h: commodity avg `0.1091` n `13`; crypto_alt avg `0.2144` n `240`; crypto_major avg `0.4714` n `8`; equity avg `0.0341` n `169`; fx avg `-0.011` n `6`; index avg `0.0184` n `27`; metal avg `-0.0395` n `21`; unknown avg `39.774` n `1264`
- 4h: commodity avg `-0.1806` n `13`; crypto_alt avg `1.1913` n `240`; crypto_major avg `1.552` n `8`; equity avg `-0.4344` n `169`; fx avg `0.0149` n `6`; index avg `-0.0622` n `27`; metal avg `-0.1233` n `21`; unknown avg `42.5129` n `1186`
- 24h: commodity avg `-0.5693` n `13`; crypto_alt avg `-3.3769` n `240`; crypto_major avg `-2.9317` n `8`; equity avg `-1.509` n `169`; fx avg `0.0678` n `6`; index avg `-0.1922` n `27`; metal avg `-0.0937` n `21`; unknown avg `44.7346` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
