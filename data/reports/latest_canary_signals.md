# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T15:52:32.685153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0451` n `13`; crypto_alt avg `0.4887` n `240`; crypto_major avg `0.4359` n `8`; equity avg `0.5128` n `169`; fx avg `0.009` n `6`; index avg `0.0302` n `27`; metal avg `0.1372` n `21`; unknown avg `-0.1679` n `1278`
- 1h: commodity avg `-0.215` n `13`; crypto_alt avg `-0.4091` n `240`; crypto_major avg `-0.5714` n `8`; equity avg `-0.2387` n `169`; fx avg `0.009` n `6`; index avg `-0.072` n `27`; metal avg `-0.0648` n `21`; unknown avg `1.5563` n `1264`
- 4h: commodity avg `-0.0267` n `13`; crypto_alt avg `0.0581` n `240`; crypto_major avg `0.1188` n `8`; equity avg `0.321` n `169`; fx avg `0.025` n `6`; index avg `-0.0171` n `27`; metal avg `0.1398` n `21`; unknown avg `0.1176` n `1250`
- 24h: commodity avg `-0.4163` n `13`; crypto_alt avg `-3.2027` n `240`; crypto_major avg `-2.9587` n `8`; equity avg `-2.0822` n `169`; fx avg `0.2015` n `6`; index avg `-0.3147` n `27`; metal avg `0.2515` n `21`; unknown avg `0.4358` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
