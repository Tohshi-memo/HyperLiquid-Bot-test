# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T14:37:40.385634+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.6654` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.6282` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.563` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.6261` n `240`; crypto_major avg `-0.7197` n `8`; equity avg `-1.6682` n `169`; fx avg `-0.007` n `6`; index avg `-0.1157` n `27`; metal avg `-0.0035` n `21`; unknown avg `1.1512` n `1270`
- 1h: commodity avg `-0.075` n `13`; crypto_alt avg `-0.6997` n `240`; crypto_major avg `-0.9524` n `8`; equity avg `-1.5921` n `169`; fx avg `-0.0162` n `6`; index avg `-0.093` n `27`; metal avg `-0.0252` n `21`; unknown avg `207.057` n `1258`
- 4h: commodity avg `-0.2791` n `13`; crypto_alt avg `-1.6366` n `240`; crypto_major avg `-2.8421` n `8`; equity avg `-2.6263` n `169`; fx avg `-0.0025` n `6`; index avg `-0.1767` n `27`; metal avg `-0.2139` n `21`; unknown avg `0.7475` n `1242`
- 24h: commodity avg `-0.3221` n `13`; crypto_alt avg `-0.5223` n `240`; crypto_major avg `-1.2308` n `8`; equity avg `-4.2123` n `169`; fx avg `-0.0767` n `6`; index avg `-0.2901` n `27`; metal avg `-0.2987` n `21`; unknown avg `2.2977` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1204`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
