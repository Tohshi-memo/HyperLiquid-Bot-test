# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T19:22:23.215984+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.1132` n `240`; crypto_major avg `-0.2339` n `8`; equity avg `-0.0203` n `169`; fx avg `0.0047` n `6`; index avg `-0.0082` n `27`; metal avg `-0.007` n `21`; unknown avg `0.0296` n `1269`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.3101` n `240`; crypto_major avg `-0.0711` n `8`; equity avg `0.2067` n `169`; fx avg `0.0175` n `6`; index avg `0.0079` n `27`; metal avg `0.0012` n `21`; unknown avg `202.0569` n `1255`
- 4h: commodity avg `-0.0402` n `13`; crypto_alt avg `-0.4966` n `240`; crypto_major avg `-0.0686` n `8`; equity avg `0.3099` n `169`; fx avg `0.0284` n `6`; index avg `0.0443` n `27`; metal avg `0.0391` n `21`; unknown avg `64.0009` n `1207`
- 24h: commodity avg `0.0951` n `13`; crypto_alt avg `5.6788` n `240`; crypto_major avg `7.2603` n `8`; equity avg `2.0062` n `169`; fx avg `0.0664` n `6`; index avg `0.1291` n `27`; metal avg `0.1765` n `21`; unknown avg `30.0105` n `1077`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1291`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
