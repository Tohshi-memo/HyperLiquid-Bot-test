# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T10:52:28.669989+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.1517` n `240`; crypto_major avg `-0.0787` n `8`; equity avg `0.1556` n `170`; fx avg `-0.007` n `6`; index avg `0.0114` n `27`; metal avg `-0.0142` n `21`; unknown avg `-0.0747` n `1278`
- 1h: commodity avg `0.0062` n `13`; crypto_alt avg `0.1709` n `240`; crypto_major avg `0.6138` n `8`; equity avg `0.1479` n `170`; fx avg `-0.0005` n `6`; index avg `0.011` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.3397` n `1260`
- 4h: commodity avg `0.0461` n `13`; crypto_alt avg `0.6012` n `240`; crypto_major avg `0.7108` n `8`; equity avg `1.0007` n `170`; fx avg `0.051` n `6`; index avg `0.1172` n `27`; metal avg `-0.0329` n `21`; unknown avg `137.8199` n `1170`
- 24h: commodity avg `0.9786` n `13`; crypto_alt avg `3.0272` n `240`; crypto_major avg `3.1437` n `8`; equity avg `4.9259` n `170`; fx avg `-0.1466` n `6`; index avg `0.4529` n `27`; metal avg `0.6576` n `21`; unknown avg `2.9576` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
