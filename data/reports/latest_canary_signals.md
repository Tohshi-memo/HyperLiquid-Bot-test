# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T15:07:28.215235+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1003` n `13`; crypto_alt avg `-0.13` n `240`; crypto_major avg `-0.2924` n `8`; equity avg `-0.2252` n `168`; fx avg `-0.0598` n `6`; index avg `-0.0126` n `27`; metal avg `-0.1228` n `21`; unknown avg `1.8379` n `1252`
- 1h: commodity avg `0.2632` n `13`; crypto_alt avg `0.3103` n `240`; crypto_major avg `-0.0441` n `8`; equity avg `0.475` n `168`; fx avg `-0.0522` n `6`; index avg `0.029` n `27`; metal avg `-0.0915` n `21`; unknown avg `7.6159` n `1260`
- 4h: commodity avg `1.1075` n `13`; crypto_alt avg `-0.3978` n `240`; crypto_major avg `-0.8023` n `8`; equity avg `-0.0127` n `168`; fx avg `-0.1182` n `6`; index avg `-0.0239` n `27`; metal avg `-0.2843` n `21`; unknown avg `2.606` n `1250`
- 24h: commodity avg `0.9459` n `13`; crypto_alt avg `3.486` n `240`; crypto_major avg `3.3075` n `8`; equity avg `2.396` n `168`; fx avg `0.0044` n `6`; index avg `0.1902` n `27`; metal avg `0.0846` n `21`; unknown avg `45.3565` n `1118`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0455`, n `668`, weak_sample_signal
