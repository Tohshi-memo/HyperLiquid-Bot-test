# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T12:37:28.484996+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6529` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.6257` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.4848` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0086` n `13`; crypto_alt avg `0.7478` n `240`; crypto_major avg `0.6456` n `8`; equity avg `0.3021` n `169`; fx avg `0.0141` n `6`; index avg `0.0299` n `27`; metal avg `0.0697` n `21`; unknown avg `0.5335` n `1278`
- 1h: commodity avg `0.0156` n `13`; crypto_alt avg `1.0255` n `240`; crypto_major avg `0.9284` n `8`; equity avg `0.4927` n `169`; fx avg `0.0347` n `6`; index avg `0.0452` n `27`; metal avg `0.0948` n `21`; unknown avg `0.7479` n `1254`
- 4h: commodity avg `-0.0341` n `13`; crypto_alt avg `2.2237` n `240`; crypto_major avg `2.6188` n `8`; equity avg `0.134` n `169`; fx avg `0.0307` n `6`; index avg `0.0042` n `27`; metal avg `-0.0069` n `21`; unknown avg `35.2022` n `1212`
- 24h: commodity avg `-0.3737` n `13`; crypto_alt avg `-2.1404` n `240`; crypto_major avg `-1.9903` n `8`; equity avg `-0.8284` n `169`; fx avg `0.1259` n `6`; index avg `-0.1271` n `27`; metal avg `-0.1234` n `21`; unknown avg `37.675` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.139`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
