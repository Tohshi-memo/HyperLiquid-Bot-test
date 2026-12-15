# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T09:07:29.963598+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1086` n `13`; crypto_alt avg `0.4645` n `240`; crypto_major avg `0.292` n `8`; equity avg `0.1272` n `169`; fx avg `-0.0071` n `6`; index avg `0.0213` n `27`; metal avg `0.0313` n `21`; unknown avg `1.7819` n `1258`
- 1h: commodity avg `-0.2054` n `13`; crypto_alt avg `0.9025` n `240`; crypto_major avg `0.8321` n `8`; equity avg `0.1248` n `169`; fx avg `0.0039` n `6`; index avg `0.0011` n `27`; metal avg `-0.014` n `21`; unknown avg `1.0661` n `1226`
- 4h: commodity avg `-0.246` n `13`; crypto_alt avg `-0.342` n `240`; crypto_major avg `-0.407` n `8`; equity avg `0.2209` n `169`; fx avg `-0.0013` n `6`; index avg `0.0432` n `27`; metal avg `0.0163` n `21`; unknown avg `1.4472` n `1171`
- 24h: commodity avg `-0.5452` n `13`; crypto_alt avg `-3.8359` n `240`; crypto_major avg `-3.887` n `8`; equity avg `-1.2033` n `169`; fx avg `0.0734` n `6`; index avg `-0.1602` n `27`; metal avg `0.0433` n `21`; unknown avg `0.9484` n `1119`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1554`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1373`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
