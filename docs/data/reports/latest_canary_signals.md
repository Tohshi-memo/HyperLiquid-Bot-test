# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T18:52:33.918714+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0141` n `13`; crypto_alt avg `-0.1298` n `240`; crypto_major avg `0.1946` n `8`; equity avg `-0.0047` n `170`; fx avg `-0.0054` n `6`; index avg `-0.0019` n `27`; metal avg `0.0043` n `21`; unknown avg `0.363` n `1288`
- 1h: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.058` n `240`; crypto_major avg `0.2629` n `8`; equity avg `-0.0375` n `170`; fx avg `0.0033` n `6`; index avg `-0.0005` n `27`; metal avg `0.0085` n `21`; unknown avg `0.1748` n `1246`
- 4h: commodity avg `-0.0096` n `13`; crypto_alt avg `-0.7336` n `240`; crypto_major avg `-0.7566` n `8`; equity avg `-0.1889` n `170`; fx avg `0.013` n `6`; index avg `-0.0201` n `27`; metal avg `-0.015` n `21`; unknown avg `0.4574` n `1210`
- 24h: commodity avg `-0.1753` n `13`; crypto_alt avg `1.2137` n `240`; crypto_major avg `2.2237` n `8`; equity avg `0.7` n `170`; fx avg `0.0668` n `6`; index avg `-0.0111` n `27`; metal avg `0.02` n `21`; unknown avg `26.5716` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
