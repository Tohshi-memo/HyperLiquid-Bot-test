# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T20:37:45.720964+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1412` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.9372` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0252` n `13`; crypto_alt avg `0.263` n `240`; crypto_major avg `0.2728` n `8`; equity avg `0.1487` n `170`; fx avg `0.013` n `6`; index avg `0.0113` n `27`; metal avg `0.0278` n `21`; unknown avg `11.1702` n `1280`
- 1h: commodity avg `0.1401` n `13`; crypto_alt avg `0.4908` n `240`; crypto_major avg `0.7108` n `8`; equity avg `0.7358` n `170`; fx avg `0.0102` n `6`; index avg `0.0562` n `27`; metal avg `0.0914` n `21`; unknown avg `10.8032` n `1252`
- 4h: commodity avg `0.1871` n `13`; crypto_alt avg `1.6025` n `240`; crypto_major avg `2.3283` n `8`; equity avg `2.8339` n `170`; fx avg `0.0042` n `6`; index avg `0.3059` n `27`; metal avg `0.3911` n `21`; unknown avg `15.4205` n `1252`
- 24h: commodity avg `0.8808` n `13`; crypto_alt avg `-0.8627` n `240`; crypto_major avg `-2.4428` n `8`; equity avg `3.0307` n `170`; fx avg `-0.047` n `6`; index avg `0.303` n `27`; metal avg `-0.3664` n `21`; unknown avg `7.7764` n `1147`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
