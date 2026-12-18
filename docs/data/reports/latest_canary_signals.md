# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T01:07:35.241153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1182` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.0175` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.0122` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0398` n `13`; crypto_alt avg `-0.078` n `240`; crypto_major avg `0.0403` n `8`; equity avg `-0.1383` n `170`; fx avg `0.0225` n `6`; index avg `-0.0151` n `27`; metal avg `-0.086` n `21`; unknown avg `0.2995` n `1263`
- 1h: commodity avg `0.0343` n `13`; crypto_alt avg `0.4741` n `240`; crypto_major avg `0.1272` n `8`; equity avg `0.472` n `170`; fx avg `0.0318` n `6`; index avg `0.0907` n `27`; metal avg `-0.0795` n `21`; unknown avg `2.2652` n `1263`
- 4h: commodity avg `-0.0387` n `13`; crypto_alt avg `-0.89` n `240`; crypto_major avg `-2.1569` n `8`; equity avg `-1.238` n `170`; fx avg `-0.0203` n `6`; index avg `-0.1394` n `27`; metal avg `-0.1447` n `21`; unknown avg `1.296` n `1223`
- 24h: commodity avg `0.1617` n `13`; crypto_alt avg `4.1216` n `240`; crypto_major avg `2.0162` n `8`; equity avg `3.2328` n `170`; fx avg `-0.106` n `6`; index avg `0.362` n `27`; metal avg `0.3979` n `21`; unknown avg `286.815` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.201`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1653`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1594`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
