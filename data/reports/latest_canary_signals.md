# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T21:22:32.449307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.1308` n `240`; crypto_major avg `0.084` n `8`; equity avg `0.0477` n `169`; fx avg `-0.0059` n `6`; index avg `0.0132` n `27`; metal avg `-0.0036` n `21`; unknown avg `2.8042` n `1269`
- 1h: commodity avg `0.0223` n `13`; crypto_alt avg `-0.1169` n `240`; crypto_major avg `-0.0432` n `8`; equity avg `-0.4213` n `169`; fx avg `-0.0131` n `6`; index avg `-0.0547` n `27`; metal avg `-0.0149` n `21`; unknown avg `2.2617` n `1241`
- 4h: commodity avg `-0.0274` n `13`; crypto_alt avg `0.1257` n `240`; crypto_major avg `0.4478` n `8`; equity avg `-0.0573` n `169`; fx avg `0.0085` n `6`; index avg `-0.0245` n `27`; metal avg `0.0002` n `21`; unknown avg `8.7074` n `1197`
- 24h: commodity avg `0.0974` n `13`; crypto_alt avg `4.7819` n `240`; crypto_major avg `6.5013` n `8`; equity avg `1.5991` n `169`; fx avg `-0.0316` n `6`; index avg `0.1013` n `27`; metal avg `0.1218` n `21`; unknown avg `77.239` n `1065`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1512`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
