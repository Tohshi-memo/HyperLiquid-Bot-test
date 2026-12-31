# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T16:22:30.248307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6105` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.4743` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.246` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.21` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.6398` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5543` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0077` n `13`; crypto_alt avg `0.0051` n `240`; crypto_major avg `-0.2041` n `8`; equity avg `-0.028` n `212`; fx avg `-0.0098` n `6`; index avg `-0.008` n `27`; metal avg `-0.0424` n `21`; unknown avg `0.3001` n `1506`
- 1h: commodity avg `0.1299` n `13`; crypto_alt avg `-1.269` n `240`; crypto_major avg `-1.7181` n `8`; equity avg `-0.5836` n `212`; fx avg `0.0065` n `6`; index avg `-0.0783` n `27`; metal avg `-0.2455` n `21`; unknown avg `8.851` n `1458`
- 4h: commodity avg `0.155` n `13`; crypto_alt avg `-2.3958` n `240`; crypto_major avg `-2.3193` n `8`; equity avg `-0.765` n `212`; fx avg `-0.0518` n `6`; index avg `-0.0733` n `27`; metal avg `0.2912` n `21`; unknown avg `5.7657` n `1458`
- 24h: commodity avg `1.0914` n `13`; crypto_alt avg `-0.3923` n `240`; crypto_major avg `1.0836` n `8`; equity avg `-1.1053` n `212`; fx avg `-0.1271` n `6`; index avg `-0.1516` n `27`; metal avg `1.3088` n `21`; unknown avg `15.9532` n `1087`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.149`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1317`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
