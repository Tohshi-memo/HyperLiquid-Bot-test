# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T11:52:29.447831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0236` n `13`; crypto_alt avg `-0.0965` n `240`; crypto_major avg `-0.0468` n `8`; equity avg `-0.0223` n `169`; fx avg `0.0005` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.9182` n `1273`
- 1h: commodity avg `0.0166` n `13`; crypto_alt avg `0.2548` n `240`; crypto_major avg `0.0292` n `8`; equity avg `0.0548` n `169`; fx avg `-0.0188` n `6`; index avg `0.0134` n `27`; metal avg `0.0031` n `21`; unknown avg `1.4376` n `1255`
- 4h: commodity avg `0.0255` n `13`; crypto_alt avg `1.8754` n `240`; crypto_major avg `1.3475` n `8`; equity avg `0.3957` n `169`; fx avg `-0.031` n `6`; index avg `0.0349` n `27`; metal avg `0.0303` n `21`; unknown avg `55.0237` n `1159`
- 24h: commodity avg `0.0625` n `13`; crypto_alt avg `4.459` n `240`; crypto_major avg `4.1168` n `8`; equity avg `0.8298` n `169`; fx avg `0.0421` n `6`; index avg `-0.0269` n `27`; metal avg `0.061` n `21`; unknown avg `230.3135` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
