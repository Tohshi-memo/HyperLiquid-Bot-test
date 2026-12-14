# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T20:52:26.916955+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `-0.1472` n `240`; crypto_major avg `-0.0319` n `8`; equity avg `-0.2298` n `169`; fx avg `-0.0018` n `6`; index avg `-0.022` n `27`; metal avg `-0.0053` n `21`; unknown avg `2.0396` n `1279`
- 1h: commodity avg `-0.0448` n `13`; crypto_alt avg `-0.7284` n `240`; crypto_major avg `-0.5762` n `8`; equity avg `-0.7403` n `169`; fx avg `0.0006` n `6`; index avg `-0.0694` n `27`; metal avg `0.0349` n `21`; unknown avg `7.7065` n `1253`
- 4h: commodity avg `0.0173` n `13`; crypto_alt avg `-0.767` n `240`; crypto_major avg `-0.1752` n `8`; equity avg `-0.6077` n `169`; fx avg `-0.0125` n `6`; index avg `-0.0689` n `27`; metal avg `-0.0498` n `21`; unknown avg `3.2264` n `1245`
- 24h: commodity avg `-0.1259` n `13`; crypto_alt avg `-2.4165` n `240`; crypto_major avg `-2.1243` n `8`; equity avg `-1.8132` n `169`; fx avg `-0.1084` n `6`; index avg `-0.1709` n `27`; metal avg `-0.8777` n `21`; unknown avg `0.9303` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
