# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T00:07:27.970548+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `0.0413` n `240`; crypto_major avg `0.0221` n `8`; equity avg `-0.0141` n `169`; fx avg `0.0004` n `6`; index avg `0.0012` n `27`; metal avg `-0.0218` n `21`; unknown avg `0.0438` n `1250`
- 1h: commodity avg `0.0032` n `13`; crypto_alt avg `-0.0628` n `240`; crypto_major avg `-0.4408` n `8`; equity avg `-0.0867` n `169`; fx avg `0.0027` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0315` n `21`; unknown avg `0.417` n `1252`
- 4h: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.4521` n `240`; crypto_major avg `-0.3376` n `8`; equity avg `-0.1543` n `169`; fx avg `0.0092` n `6`; index avg `-0.0206` n `27`; metal avg `-0.0325` n `21`; unknown avg `7.8853` n `1180`
- 24h: commodity avg `-0.0585` n `13`; crypto_alt avg `-0.9472` n `240`; crypto_major avg `-0.0145` n `8`; equity avg `0.2636` n `169`; fx avg `0.0218` n `6`; index avg `-0.0214` n `27`; metal avg `-0.0071` n `21`; unknown avg `108.5472` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1382`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
