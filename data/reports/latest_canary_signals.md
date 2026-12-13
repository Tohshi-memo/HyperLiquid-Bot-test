# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T08:07:32.280613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0003` n `13`; crypto_alt avg `-0.03` n `240`; crypto_major avg `-0.0642` n `8`; equity avg `0.0043` n `169`; fx avg `0.0013` n `6`; index avg `0.0013` n `27`; metal avg `0.0004` n `21`; unknown avg `1.3412` n `1242`
- 1h: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.1562` n `240`; crypto_major avg `0.2931` n `8`; equity avg `0.1085` n `169`; fx avg `-0.0028` n `6`; index avg `0.0099` n `27`; metal avg `0.0087` n `21`; unknown avg `0.075` n `1240`
- 4h: commodity avg `0.0146` n `13`; crypto_alt avg `0.8094` n `240`; crypto_major avg `1.2642` n `8`; equity avg `0.453` n `169`; fx avg `-0.0037` n `6`; index avg `0.0535` n `27`; metal avg `0.0214` n `21`; unknown avg `168.0264` n `1192`
- 24h: commodity avg `0.173` n `13`; crypto_alt avg `0.8842` n `240`; crypto_major avg `1.8308` n `8`; equity avg `0.6997` n `169`; fx avg `0.0138` n `6`; index avg `0.0519` n `27`; metal avg `0.0319` n `21`; unknown avg `111.4078` n `1095`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1531`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1395`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
