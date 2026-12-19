# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T21:22:32.542641+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `0.1` n `240`; crypto_major avg `0.1933` n `8`; equity avg `0.0377` n `170`; fx avg `-0.0007` n `6`; index avg `0.0033` n `27`; metal avg `0.001` n `21`; unknown avg `0.1471` n `1286`
- 1h: commodity avg `0.0165` n `13`; crypto_alt avg `0.5984` n `240`; crypto_major avg `0.5006` n `8`; equity avg `0.0934` n `170`; fx avg `0.0044` n `6`; index avg `0.008` n `27`; metal avg `0.0098` n `21`; unknown avg `4.9135` n `1138`
- 4h: commodity avg `0.0129` n `13`; crypto_alt avg `0.0044` n `240`; crypto_major avg `0.303` n `8`; equity avg `-0.008` n `170`; fx avg `0.0045` n `6`; index avg `0.0077` n `27`; metal avg `0.0102` n `21`; unknown avg `5.9312` n `1088`
- 24h: commodity avg `-0.1275` n `13`; crypto_alt avg `2.0344` n `240`; crypto_major avg `3.2213` n `8`; equity avg `0.3855` n `170`; fx avg `0.0704` n `6`; index avg `0.0151` n `27`; metal avg `0.0935` n `21`; unknown avg `24.6954` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
