# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T13:07:38.280311+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.015` n `13`; crypto_alt avg `-0.4298` n `240`; crypto_major avg `-0.7332` n `8`; equity avg `-0.1038` n `198`; fx avg `-0.0031` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0135` n `21`; unknown avg `5.427` n `1352`
- 1h: commodity avg `0.0596` n `13`; crypto_alt avg `-0.6008` n `240`; crypto_major avg `-0.8945` n `8`; equity avg `-0.0995` n `198`; fx avg `-0.0057` n `6`; index avg `-0.0152` n `27`; metal avg `0.0101` n `21`; unknown avg `6.4147` n `1347`
- 4h: commodity avg `0.1818` n `13`; crypto_alt avg `-0.3079` n `240`; crypto_major avg `-0.229` n `8`; equity avg `0.0491` n `198`; fx avg `-0.0396` n `6`; index avg `0.0126` n `27`; metal avg `0.0346` n `21`; unknown avg `10.4169` n `1336`
- 24h: commodity avg `-0.111` n `13`; crypto_alt avg `0.9458` n `240`; crypto_major avg `1.481` n `8`; equity avg `0.1878` n `198`; fx avg `-0.0102` n `6`; index avg `-0.026` n `27`; metal avg `0.0584` n `21`; unknown avg `0.1647` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
