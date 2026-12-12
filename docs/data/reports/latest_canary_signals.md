# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T17:37:23.980444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0608` n `13`; crypto_alt avg `0.0052` n `240`; crypto_major avg `0.0024` n `8`; equity avg `-0.0301` n `169`; fx avg `-0.0079` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.0476` n `1272`
- 1h: commodity avg `0.0473` n `13`; crypto_alt avg `0.0451` n `240`; crypto_major avg `-0.3521` n `8`; equity avg `-0.0316` n `169`; fx avg `-0.0124` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0146` n `21`; unknown avg `1.0769` n `1258`
- 4h: commodity avg `0.0325` n `13`; crypto_alt avg `0.6798` n `240`; crypto_major avg `-0.2121` n `8`; equity avg `-0.001` n `169`; fx avg `-0.0073` n `6`; index avg `-0.0046` n `27`; metal avg `0.0158` n `21`; unknown avg `0.5422` n `1241`
- 24h: commodity avg `-0.2766` n `13`; crypto_alt avg `0.0249` n `240`; crypto_major avg `1.6372` n `8`; equity avg `0.3674` n `169`; fx avg `-0.006` n `6`; index avg `-0.0195` n `27`; metal avg `0.1927` n `21`; unknown avg `0.4084` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
