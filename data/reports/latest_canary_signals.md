# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T17:07:28.330198+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.5235` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.2275` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.1011` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.3616` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.31` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0727` n `13`; crypto_alt avg `-0.2455` n `240`; crypto_major avg `-0.0447` n `8`; equity avg `0.0335` n `212`; fx avg `0.0026` n `6`; index avg `-0.0014` n `27`; metal avg `0.0601` n `21`; unknown avg `-0.0283` n `1472`
- 1h: commodity avg `-0.1022` n `13`; crypto_alt avg `-0.4688` n `240`; crypto_major avg `-0.5854` n `8`; equity avg `-0.1515` n `212`; fx avg `-0.0315` n `6`; index avg `-0.0262` n `27`; metal avg `0.0208` n `21`; unknown avg `1.1708` n `1478`
- 4h: commodity avg `0.0455` n `13`; crypto_alt avg `-3.2687` n `240`; crypto_major avg `-3.182` n `8`; equity avg `-0.8204` n `212`; fx avg `-0.0489` n `6`; index avg `-0.0809` n `27`; metal avg `0.3415` n `21`; unknown avg `11.5455` n `1460`
- 24h: commodity avg `1.0406` n `13`; crypto_alt avg `-0.613` n `240`; crypto_major avg `0.8559` n `8`; equity avg `-1.3067` n `212`; fx avg `-0.1333` n `6`; index avg `-0.1492` n `27`; metal avg `1.4655` n `21`; unknown avg `1.929` n `1077`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1405`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
