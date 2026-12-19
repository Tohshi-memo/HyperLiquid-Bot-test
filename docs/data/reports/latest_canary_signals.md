# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T20:52:31.148979+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.1537` n `240`; crypto_major avg `0.0977` n `8`; equity avg `0.0288` n `170`; fx avg `0.0059` n `6`; index avg `0.0023` n `27`; metal avg `0.0007` n `21`; unknown avg `0.6636` n `1286`
- 1h: commodity avg `-0.0012` n `13`; crypto_alt avg `0.0354` n `240`; crypto_major avg `0.1133` n `8`; equity avg `0.0323` n `170`; fx avg `0.0048` n `6`; index avg `0.0045` n `27`; metal avg `0.0014` n `21`; unknown avg `4.936` n `1238`
- 4h: commodity avg `-0.0048` n `13`; crypto_alt avg `-0.5912` n `240`; crypto_major avg `-0.2864` n `8`; equity avg `-0.0847` n `170`; fx avg `0.0062` n `6`; index avg `-0.0036` n `27`; metal avg `-0.004` n `21`; unknown avg `4.9329` n `1206`
- 24h: commodity avg `-0.1266` n `13`; crypto_alt avg `1.6904` n `240`; crypto_major avg `2.9844` n `8`; equity avg `0.7447` n `170`; fx avg `0.0564` n `6`; index avg `0.0228` n `27`; metal avg `0.087` n `21`; unknown avg `27.2773` n `891`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
