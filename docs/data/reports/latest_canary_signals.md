# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T04:07:54.854327+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.0587` n `240`; crypto_major avg `-0.0043` n `8`; equity avg `-0.1108` n `170`; fx avg `0.0053` n `6`; index avg `-0.0141` n `27`; metal avg `-0.0383` n `21`; unknown avg `1.5454` n `1249`
- 1h: commodity avg `-0.0429` n `13`; crypto_alt avg `0.1933` n `240`; crypto_major avg `0.5202` n `8`; equity avg `-0.0663` n `170`; fx avg `0.0065` n `6`; index avg `0.0059` n `27`; metal avg `-0.0209` n `21`; unknown avg `2.3105` n `1247`
- 4h: commodity avg `0.0178` n `13`; crypto_alt avg `-0.133` n `240`; crypto_major avg `-0.7042` n `8`; equity avg `-0.1779` n `170`; fx avg `0.0551` n `6`; index avg `0.0235` n `27`; metal avg `-0.2108` n `21`; unknown avg `6.9206` n `1245`
- 24h: commodity avg `-0.117` n `13`; crypto_alt avg `2.0775` n `240`; crypto_major avg `0.2076` n `8`; equity avg `1.9175` n `170`; fx avg `-0.0613` n `6`; index avg `0.2593` n `27`; metal avg `0.0679` n `21`; unknown avg `285.981` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1532`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
