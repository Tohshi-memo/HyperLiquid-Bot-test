# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T19:07:33.514965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0495` n `13`; crypto_alt avg `0.039` n `240`; crypto_major avg `-0.0032` n `8`; equity avg `0.0036` n `198`; fx avg `-0.0021` n `6`; index avg `0.0002` n `27`; metal avg `0.0012` n `21`; unknown avg `7.8049` n `1356`
- 1h: commodity avg `0.0306` n `13`; crypto_alt avg `0.2654` n `240`; crypto_major avg `0.3633` n `8`; equity avg `0.02` n `198`; fx avg `-0.0027` n `6`; index avg `0.0027` n `27`; metal avg `0.0132` n `21`; unknown avg `6.1099` n `1360`
- 4h: commodity avg `-0.0642` n `13`; crypto_alt avg `0.1206` n `240`; crypto_major avg `0.2109` n `8`; equity avg `0.1104` n `198`; fx avg `0.004` n `6`; index avg `0.0119` n `27`; metal avg `0.0323` n `21`; unknown avg `13.4902` n `1346`
- 24h: commodity avg `0.0363` n `13`; crypto_alt avg `0.4882` n `240`; crypto_major avg `1.4123` n `8`; equity avg `-0.0821` n `198`; fx avg `-0.0513` n `6`; index avg `-0.0463` n `27`; metal avg `0.0936` n `21`; unknown avg `6.2888` n `1120`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
