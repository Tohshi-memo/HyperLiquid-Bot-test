# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T23:52:38.719592+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.5861` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.4417` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.4208` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.9128` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.8146` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0425` n `13`; crypto_alt avg `-0.1027` n `240`; crypto_major avg `-0.1495` n `8`; equity avg `0.1044` n `170`; fx avg `0.0002` n `6`; index avg `-0.0051` n `27`; metal avg `-0.0064` n `21`; unknown avg `1.7684` n `1279`
- 1h: commodity avg `-0.101` n `13`; crypto_alt avg `-1.3448` n `240`; crypto_major avg `-1.9243` n `8`; equity avg `-0.6949` n `170`; fx avg `0.0027` n `6`; index avg `-0.1097` n `27`; metal avg `-0.0115` n `21`; unknown avg `4.9091` n `1247`
- 4h: commodity avg `-0.0181` n `13`; crypto_alt avg `-1.6632` n `240`; crypto_major avg `-2.6042` n `8`; equity avg `-1.7926` n `170`; fx avg `-0.0008` n `6`; index avg `-0.1834` n `27`; metal avg `-0.1625` n `21`; unknown avg `6.3928` n `1199`
- 24h: commodity avg `0.1762` n `13`; crypto_alt avg `3.3705` n `240`; crypto_major avg `2.3026` n `8`; equity avg `2.8065` n `170`; fx avg `-0.1081` n `6`; index avg `0.292` n `27`; metal avg `0.5248` n `21`; unknown avg `289.3329` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1808`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1636`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1601`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
