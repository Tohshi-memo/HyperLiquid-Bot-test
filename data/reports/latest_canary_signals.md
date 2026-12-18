# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T00:37:47.538728+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1652` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.9906` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9887` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0239` n `13`; crypto_alt avg `0.0312` n `240`; crypto_major avg `-0.2844` n `8`; equity avg `0.1046` n `170`; fx avg `0.0279` n `6`; index avg `0.0203` n `27`; metal avg `0.0151` n `21`; unknown avg `-0.0149` n `1279`
- 1h: commodity avg `0.0063` n `13`; crypto_alt avg `0.8448` n `240`; crypto_major avg `0.6097` n `8`; equity avg `0.4071` n `170`; fx avg `-0.0306` n `6`; index avg `0.0099` n `27`; metal avg `-0.0129` n `21`; unknown avg `0.0143` n `1245`
- 4h: commodity avg `-0.0045` n `13`; crypto_alt avg `-0.9156` n `240`; crypto_major avg `-2.1697` n `8`; equity avg `-1.5985` n `170`; fx avg `-0.0328` n `6`; index avg `-0.1791` n `27`; metal avg `-0.181` n `21`; unknown avg `1.8433` n `1199`
- 24h: commodity avg `0.2365` n `13`; crypto_alt avg `4.2498` n `240`; crypto_major avg `2.4972` n `8`; equity avg `3.2433` n `170`; fx avg `-0.1137` n `6`; index avg `0.3308` n `27`; metal avg `0.4926` n `21`; unknown avg `286.966` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1657`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1604`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
