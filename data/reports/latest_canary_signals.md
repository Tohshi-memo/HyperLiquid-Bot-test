# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T16:37:48.203546+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1394` n `13`; crypto_alt avg `0.1605` n `240`; crypto_major avg `-0.0177` n `8`; equity avg `0.0263` n `170`; fx avg `0.0136` n `6`; index avg `0.0056` n `27`; metal avg `-0.0412` n `21`; unknown avg `-0.2911` n `1280`
- 1h: commodity avg `0.1289` n `13`; crypto_alt avg `0.523` n `240`; crypto_major avg `0.5464` n `8`; equity avg `0.8269` n `170`; fx avg `0.0667` n `6`; index avg `0.0855` n `27`; metal avg `0.0194` n `21`; unknown avg `-0.5195` n `1246`
- 4h: commodity avg `0.0758` n `13`; crypto_alt avg `1.0521` n `240`; crypto_major avg `0.635` n `8`; equity avg `1.7376` n `170`; fx avg `-0.0127` n `6`; index avg `0.199` n `27`; metal avg `-0.0668` n `21`; unknown avg `-0.3548` n `1246`
- 24h: commodity avg `0.4771` n `13`; crypto_alt avg `6.4646` n `240`; crypto_major avg `7.0853` n `8`; equity avg `7.4769` n `170`; fx avg `-0.1173` n `6`; index avg `0.6819` n `27`; metal avg `0.9685` n `21`; unknown avg `10.6035` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1737`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1609`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1441`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
