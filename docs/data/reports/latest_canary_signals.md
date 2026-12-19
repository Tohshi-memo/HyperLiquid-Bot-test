# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T19:22:26.608883+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0033` n `13`; crypto_alt avg `0.2078` n `240`; crypto_major avg `0.2894` n `8`; equity avg `0.06` n `170`; fx avg `-0.0013` n `6`; index avg `0.0043` n `27`; metal avg `0.0062` n `21`; unknown avg `5.5714` n `1290`
- 1h: commodity avg `0.0084` n `13`; crypto_alt avg `0.1637` n `240`; crypto_major avg `0.6745` n `8`; equity avg `0.061` n `170`; fx avg `0.0012` n `6`; index avg `-0.0007` n `27`; metal avg `0.0127` n `21`; unknown avg `5.0321` n `1270`
- 4h: commodity avg `0.0075` n `13`; crypto_alt avg `-0.4629` n `240`; crypto_major avg `-0.4766` n `8`; equity avg `-0.1533` n `170`; fx avg `0.0126` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.2255` n `1216`
- 24h: commodity avg `-0.0515` n `13`; crypto_alt avg `1.6935` n `240`; crypto_major avg `2.7092` n `8`; equity avg `0.9327` n `170`; fx avg `0.0316` n `6`; index avg `0.0129` n `27`; metal avg `0.0905` n `21`; unknown avg `28.0704` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
