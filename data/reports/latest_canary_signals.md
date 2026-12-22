# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T08:07:30.726229+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.3212` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.9588` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.878` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0383` n `13`; crypto_alt avg `0.1536` n `240`; crypto_major avg `-0.1095` n `8`; equity avg `-0.1271` n `188`; fx avg `0.0353` n `6`; index avg `-0.0083` n `27`; metal avg `-0.018` n `21`; unknown avg `-0.0437` n `1240`
- 1h: commodity avg `-0.0118` n `13`; crypto_alt avg `0.5147` n `240`; crypto_major avg `0.3225` n `8`; equity avg `-0.237` n `188`; fx avg `0.0204` n `6`; index avg `-0.0091` n `27`; metal avg `0.0042` n `21`; unknown avg `0.6143` n `1242`
- 4h: commodity avg `0.2505` n `13`; crypto_alt avg `-1.4325` n `240`; crypto_major avg `-2.0707` n `8`; equity avg `-1.4346` n `188`; fx avg `0.003` n `6`; index avg `-0.1119` n `27`; metal avg `-0.1927` n `21`; unknown avg `2.8521` n `1208`
- 24h: commodity avg `0.6197` n `13`; crypto_alt avg `-2.9321` n `240`; crypto_major avg `-3.0005` n `8`; equity avg `-3.229` n `187`; fx avg `0.1106` n `6`; index avg `-0.2554` n `27`; metal avg `-0.4737` n `21`; unknown avg `0.1574` n `850`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
