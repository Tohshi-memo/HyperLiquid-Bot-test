# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T12:07:47.861535+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0443` n `13`; crypto_alt avg `0.0603` n `240`; crypto_major avg `-0.0514` n `8`; equity avg `-0.0443` n `170`; fx avg `-0.0621` n `6`; index avg `0.0033` n `27`; metal avg `-0.0035` n `21`; unknown avg `0.1545` n `1248`
- 1h: commodity avg `0.0318` n `13`; crypto_alt avg `0.1595` n `240`; crypto_major avg `0.0045` n `8`; equity avg `-0.0021` n `170`; fx avg `-0.0421` n `6`; index avg `-0.0075` n `27`; metal avg `0.0179` n `21`; unknown avg `0.1651` n `1246`
- 4h: commodity avg `0.1459` n `13`; crypto_alt avg `0.9678` n `240`; crypto_major avg `1.2829` n `8`; equity avg `1.1403` n `170`; fx avg `-0.0293` n `6`; index avg `0.1206` n `27`; metal avg `0.0831` n `21`; unknown avg `203.9673` n `1226`
- 24h: commodity avg `0.924` n `13`; crypto_alt avg `3.6003` n `240`; crypto_major avg `3.3367` n `8`; equity avg `4.4768` n `170`; fx avg `-0.0962` n `6`; index avg `0.4072` n `27`; metal avg `0.5667` n `21`; unknown avg `2.6583` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
