# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T01:22:33.039597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1091` n `13`; crypto_alt avg `-0.2341` n `240`; crypto_major avg `-0.0998` n `8`; equity avg `-0.4903` n `169`; fx avg `0.0125` n `6`; index avg `-0.039` n `27`; metal avg `-0.2796` n `21`; unknown avg `0.5884` n `1274`
- 1h: commodity avg `-0.1495` n `13`; crypto_alt avg `-0.7285` n `240`; crypto_major avg `-0.7232` n `8`; equity avg `-1.2213` n `169`; fx avg `-0.0154` n `6`; index avg `-0.1107` n `27`; metal avg `-0.4254` n `21`; unknown avg `1.3747` n `1258`
- 4h: commodity avg `-0.2872` n `13`; crypto_alt avg `-0.0385` n `240`; crypto_major avg `-0.6277` n `8`; equity avg `-0.729` n `169`; fx avg `-0.0348` n `6`; index avg `-0.1212` n `27`; metal avg `-0.5916` n `21`; unknown avg `1.2655` n `1180`
- 24h: commodity avg `-0.3387` n `13`; crypto_alt avg `0.541` n `240`; crypto_major avg `2.808` n `8`; equity avg `2.4223` n `169`; fx avg `0.0766` n `6`; index avg `0.115` n `27`; metal avg `0.1764` n `21`; unknown avg `153.3047` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
