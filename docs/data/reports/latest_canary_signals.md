# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T18:22:27.767699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0259` n `13`; crypto_alt avg `-0.1385` n `240`; crypto_major avg `-0.4153` n `8`; equity avg `-0.0876` n `169`; fx avg `-0.0102` n `6`; index avg `-0.003` n `27`; metal avg `-0.0137` n `21`; unknown avg `1.2486` n `1263`
- 1h: commodity avg `-0.028` n `13`; crypto_alt avg `-0.0323` n `240`; crypto_major avg `-0.1889` n `8`; equity avg `0.0613` n `169`; fx avg `0.0037` n `6`; index avg `0.0073` n `27`; metal avg `0.0131` n `21`; unknown avg `8.125` n `1241`
- 4h: commodity avg `-0.0255` n `13`; crypto_alt avg `0.462` n `240`; crypto_major avg `0.8089` n `8`; equity avg `0.5294` n `169`; fx avg `0.0057` n `6`; index avg `0.0978` n `27`; metal avg `0.0803` n `21`; unknown avg `168.0211` n `1207`
- 24h: commodity avg `0.0968` n `13`; crypto_alt avg `4.9962` n `240`; crypto_major avg `5.5336` n `8`; equity avg `1.339` n `169`; fx avg `0.0495` n `6`; index avg `0.0783` n `27`; metal avg `0.1674` n `21`; unknown avg `26.5004` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1414`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
