# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T21:07:27.656675+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.2784` n `240`; crypto_major avg `-0.5268` n `8`; equity avg `-0.4076` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0409` n `27`; metal avg `-0.0335` n `21`; unknown avg `22.9495` n `1229`
- 1h: commodity avg `-0.0531` n `13`; crypto_alt avg `-0.9197` n `240`; crypto_major avg `-1.0548` n `8`; equity avg `-0.9166` n `169`; fx avg `0.0023` n `6`; index avg `-0.0937` n `27`; metal avg `-0.0416` n `21`; unknown avg `23.4818` n `1225`
- 4h: commodity avg `-0.0192` n `13`; crypto_alt avg `-1.3167` n `240`; crypto_major avg `-1.0434` n `8`; equity avg `-1.1226` n `169`; fx avg `0.0049` n `6`; index avg `-0.1243` n `27`; metal avg `-0.0784` n `21`; unknown avg `80.6456` n `1207`
- 24h: commodity avg `-0.1415` n `13`; crypto_alt avg `-2.616` n `240`; crypto_major avg `-2.6929` n `8`; equity avg `-2.2363` n `169`; fx avg `-0.1201` n `6`; index avg `-0.2073` n `27`; metal avg `-0.9005` n `21`; unknown avg `0.228` n `991`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
