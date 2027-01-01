# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T13:37:25.321183+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0119` n `13`; crypto_alt avg `0.1112` n `240`; crypto_major avg `0.148` n `8`; equity avg `0.0131` n `212`; fx avg `-0.001` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0124` n `21`; unknown avg `0.3417` n `1503`
- 1h: commodity avg `-0.0552` n `13`; crypto_alt avg `0.3217` n `240`; crypto_major avg `0.4891` n `8`; equity avg `0.028` n `212`; fx avg `-0.0018` n `6`; index avg `0.0022` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.2234` n `1479`
- 4h: commodity avg `-0.1355` n `13`; crypto_alt avg `1.1854` n `240`; crypto_major avg `0.7786` n `8`; equity avg `0.0586` n `212`; fx avg `-0.0053` n `6`; index avg `0.0116` n `27`; metal avg `-0.0054` n `21`; unknown avg `0.9065` n `1461`
- 24h: commodity avg `0.069` n `13`; crypto_alt avg `-0.4723` n `240`; crypto_major avg `-1.0828` n `8`; equity avg `-0.2969` n `212`; fx avg `-0.0184` n `6`; index avg `-0.0354` n `27`; metal avg `-0.0396` n `21`; unknown avg `0.047` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
