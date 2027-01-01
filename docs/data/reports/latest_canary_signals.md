# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T14:37:44.855413+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0063` n `13`; crypto_alt avg `-0.4675` n `240`; crypto_major avg `-0.7745` n `8`; equity avg `-0.1132` n `212`; fx avg `-0.0017` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0076` n `21`; unknown avg `1.9174` n `1507`
- 1h: commodity avg `0.0113` n `13`; crypto_alt avg `-0.6681` n `240`; crypto_major avg `-0.9431` n `8`; equity avg `-0.1887` n `212`; fx avg `0.0077` n `6`; index avg `-0.0184` n `27`; metal avg `-0.017` n `21`; unknown avg `3.4733` n `1479`
- 4h: commodity avg `-0.0609` n `13`; crypto_alt avg `0.0917` n `240`; crypto_major avg `-0.4201` n `8`; equity avg `-0.1305` n `212`; fx avg `0.0018` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0336` n `21`; unknown avg `1.2885` n `1463`
- 24h: commodity avg `0.0414` n `13`; crypto_alt avg `-0.663` n `240`; crypto_major avg `-2.0483` n `8`; equity avg `-0.5872` n `212`; fx avg `0.0076` n `6`; index avg `-0.0772` n `27`; metal avg `-0.4205` n `21`; unknown avg `0.2149` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1476`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
