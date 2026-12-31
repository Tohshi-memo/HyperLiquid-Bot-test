# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T18:52:29.975641+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.228` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.13` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.9907` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9343` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0614` n `13`; crypto_alt avg `-0.0729` n `240`; crypto_major avg `-0.035` n `8`; equity avg `-0.0709` n `212`; fx avg `-0.0074` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0523` n `21`; unknown avg `0.7511` n `1504`
- 1h: commodity avg `-0.0206` n `13`; crypto_alt avg `0.1201` n `240`; crypto_major avg `0.0525` n `8`; equity avg `0.1413` n `212`; fx avg `0.0014` n `6`; index avg `0.0256` n `27`; metal avg `0.037` n `21`; unknown avg `2.6643` n `1476`
- 4h: commodity avg `0.1086` n `13`; crypto_alt avg `-1.7452` n `240`; crypto_major avg `-2.1194` n `8`; equity avg `-0.7951` n `212`; fx avg `-0.0263` n `6`; index avg `-0.1287` n `27`; metal avg `-0.1851` n `21`; unknown avg `7.957` n `1458`
- 24h: commodity avg `0.9941` n `13`; crypto_alt avg `0.1712` n `240`; crypto_major avg `1.4324` n `8`; equity avg `-1.343` n `212`; fx avg `-0.1349` n `6`; index avg `-0.1651` n `27`; metal avg `1.3478` n `21`; unknown avg `2.4601` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
