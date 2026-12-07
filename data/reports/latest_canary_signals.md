# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T15:37:35.742524+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `2.1117` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.1112` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `0.5164` n `240`; crypto_major avg `0.6308` n `8`; equity avg `0.0814` n `169`; fx avg `0.0161` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0421` n `21`; unknown avg `0.2939` n `1272`
- 1h: commodity avg `-0.009` n `13`; crypto_alt avg `1.6882` n `240`; crypto_major avg `2.1022` n `8`; equity avg `1.6665` n `169`; fx avg `0.0326` n `6`; index avg `0.0922` n `27`; metal avg `-0.0095` n `21`; unknown avg `408.1856` n `1258`
- 4h: commodity avg `-0.1923` n `13`; crypto_alt avg `0.006` n `240`; crypto_major avg `-0.7577` n `8`; equity avg `-1.2086` n `169`; fx avg `0.0008` n `6`; index avg `-0.1164` n `27`; metal avg `-0.196` n `21`; unknown avg `362.6324` n `1242`
- 24h: commodity avg `-0.3509` n `13`; crypto_alt avg `0.618` n `240`; crypto_major avg `0.2634` n `8`; equity avg `-2.8232` n `169`; fx avg `-0.0466` n `6`; index avg `-0.2209` n `27`; metal avg `-0.3447` n `21`; unknown avg `156.9859` n `1027`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
