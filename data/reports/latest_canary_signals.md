# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T16:22:41.791105+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0687` n `13`; crypto_alt avg `0.1651` n `240`; crypto_major avg `0.3126` n `8`; equity avg `-0.091` n `170`; fx avg `0.0091` n `6`; index avg `0.0079` n `27`; metal avg `0.105` n `21`; unknown avg `0.4539` n `1283`
- 1h: commodity avg `-0.1108` n `13`; crypto_alt avg `0.4828` n `240`; crypto_major avg `0.6704` n `8`; equity avg `0.4675` n `170`; fx avg `-0.0346` n `6`; index avg `0.1076` n `27`; metal avg `0.0896` n `21`; unknown avg `29.9129` n `1247`
- 4h: commodity avg `0.2403` n `13`; crypto_alt avg `0.9423` n `240`; crypto_major avg `1.4559` n `8`; equity avg `0.8769` n `170`; fx avg `-0.1187` n `6`; index avg `0.1171` n `27`; metal avg `0.0843` n `21`; unknown avg `29.3281` n `1247`
- 24h: commodity avg `0.1235` n `13`; crypto_alt avg `0.4178` n `240`; crypto_major avg `-0.3508` n `8`; equity avg `0.4367` n `170`; fx avg `-0.0357` n `6`; index avg `0.1245` n `27`; metal avg `-0.1764` n `21`; unknown avg `280.0354` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1337`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1239`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
