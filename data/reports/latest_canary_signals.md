# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T15:07:37.635824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0498` n `13`; crypto_alt avg `-0.0733` n `240`; crypto_major avg `0.0751` n `8`; equity avg `-0.0416` n `188`; fx avg `0.0017` n `6`; index avg `-0.0157` n `27`; metal avg `0.0096` n `21`; unknown avg `0.4116` n `1344`
- 1h: commodity avg `-0.0935` n `13`; crypto_alt avg `-0.073` n `240`; crypto_major avg `-0.0402` n `8`; equity avg `-0.4178` n `188`; fx avg `0.0009` n `6`; index avg `-0.0272` n `27`; metal avg `0.266` n `21`; unknown avg `1.2836` n `1346`
- 4h: commodity avg `0.3361` n `13`; crypto_alt avg `-0.7704` n `240`; crypto_major avg `-0.631` n `8`; equity avg `-0.6889` n `188`; fx avg `0.0241` n `6`; index avg `-0.0463` n `27`; metal avg `0.1749` n `21`; unknown avg `-0.0451` n `1248`
- 24h: commodity avg `0.7522` n `13`; crypto_alt avg `-1.0859` n `240`; crypto_major avg `-0.2134` n `8`; equity avg `-1.8264` n `188`; fx avg `0.0201` n `6`; index avg `-0.1812` n `27`; metal avg `-0.1318` n `21`; unknown avg `-0.5193` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
