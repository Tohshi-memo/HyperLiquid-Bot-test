# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T12:52:35.741380+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1478` n `13`; crypto_alt avg `-0.2282` n `240`; crypto_major avg `-0.1018` n `8`; equity avg `0.0589` n `186`; fx avg `0.0007` n `6`; index avg `0.0019` n `27`; metal avg `0.007` n `21`; unknown avg `1.515` n `1291`
- 1h: commodity avg `0.0097` n `13`; crypto_alt avg `-0.1701` n `240`; crypto_major avg `-0.413` n `8`; equity avg `-0.4528` n `186`; fx avg `0.0258` n `6`; index avg `-0.0377` n `27`; metal avg `-0.0378` n `21`; unknown avg `1.3135` n `1265`
- 4h: commodity avg `0.2144` n `13`; crypto_alt avg `-0.9069` n `240`; crypto_major avg `-0.555` n `8`; equity avg `-0.5937` n `186`; fx avg `0.0575` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0083` n `21`; unknown avg `0.8302` n `1237`
- 24h: commodity avg `-0.0004` n `13`; crypto_alt avg `-2.9798` n `240`; crypto_major avg `-2.7943` n `8`; equity avg `0.633` n `186`; fx avg `-0.0895` n `6`; index avg `0.0931` n `27`; metal avg `-0.0808` n `21`; unknown avg `1.2951` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal
