# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T08:22:33.937298+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1704` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.7868` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7632` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0916` n `13`; crypto_alt avg `0.2439` n `240`; crypto_major avg `0.2379` n `8`; equity avg `0.0806` n `188`; fx avg `0.0347` n `6`; index avg `0.0051` n `27`; metal avg `0.0493` n `21`; unknown avg `0.5486` n `1288`
- 1h: commodity avg `0.0936` n `13`; crypto_alt avg `0.3518` n `240`; crypto_major avg `0.2299` n `8`; equity avg `-0.1616` n `188`; fx avg `0.0407` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0375` n `21`; unknown avg `-0.1701` n `1232`
- 4h: commodity avg `0.2931` n `13`; crypto_alt avg `-1.2586` n `240`; crypto_major avg `-1.8773` n `8`; equity avg `-1.2401` n `188`; fx avg `0.0525` n `6`; index avg `-0.0905` n `27`; metal avg `-0.1141` n `21`; unknown avg `0.3035` n `1204`
- 24h: commodity avg `0.7126` n `13`; crypto_alt avg `-2.334` n `240`; crypto_major avg `-2.0799` n `8`; equity avg `-3.0261` n `187`; fx avg `0.1445` n `6`; index avg `-0.2397` n `27`; metal avg `-0.3944` n `21`; unknown avg `-0.2041` n `934`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1274`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
