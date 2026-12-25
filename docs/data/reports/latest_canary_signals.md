# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T03:52:50.518816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `0.0891` n `240`; crypto_major avg `0.2402` n `8`; equity avg `0.0179` n `198`; fx avg `0.0014` n `6`; index avg `0.0007` n `27`; metal avg `0.002` n `21`; unknown avg `0.4744` n `1366`
- 1h: commodity avg `-0.0096` n `13`; crypto_alt avg `0.0396` n `240`; crypto_major avg `0.1159` n `8`; equity avg `-0.0857` n `198`; fx avg `0.0026` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0055` n `21`; unknown avg `0.0697` n `1348`
- 4h: commodity avg `-0.072` n `13`; crypto_alt avg `-0.1346` n `240`; crypto_major avg `0.1121` n `8`; equity avg `-0.2185` n `198`; fx avg `-0.0165` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0174` n `21`; unknown avg `1.7077` n `1332`
- 24h: commodity avg `-0.4771` n `13`; crypto_alt avg `2.2795` n `240`; crypto_major avg `2.8164` n `8`; equity avg `0.7899` n `198`; fx avg `0.0261` n `6`; index avg `0.008` n `27`; metal avg `0.1112` n `21`; unknown avg `0.7059` n `1088`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
