# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T02:37:34.214021+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.0201` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.9032` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.78` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.7367` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.0205` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0114` n `13`; crypto_alt avg `-0.3569` n `240`; crypto_major avg `-0.1219` n `8`; equity avg `0.0801` n `188`; fx avg `-0.0181` n `6`; index avg `0.0113` n `27`; metal avg `0.0206` n `21`; unknown avg `-0.2003` n `1366`
- 1h: commodity avg `-0.0612` n `13`; crypto_alt avg `-0.7862` n `240`; crypto_major avg `-0.742` n `8`; equity avg `-0.321` n `188`; fx avg `-0.0144` n `6`; index avg `-0.0301` n `27`; metal avg `0.1387` n `21`; unknown avg `3.0939` n `1354`
- 4h: commodity avg `-0.2227` n `13`; crypto_alt avg `-2.5378` n `240`; crypto_major avg `-2.9594` n `8`; equity avg `-0.9389` n `188`; fx avg `-0.0029` n `6`; index avg `-0.0562` n `27`; metal avg `0.0607` n `21`; unknown avg `3.0077` n `1340`
- 24h: commodity avg `0.5495` n `13`; crypto_alt avg `0.366` n `240`; crypto_major avg `1.4538` n `8`; equity avg `-2.6891` n `188`; fx avg `0.0308` n `6`; index avg `-0.184` n `27`; metal avg `-0.1135` n `21`; unknown avg `3.4609` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
