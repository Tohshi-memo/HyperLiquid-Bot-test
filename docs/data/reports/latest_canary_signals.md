# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T02:52:28.677698+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.17` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.0946` n `240`; crypto_major avg `0.1247` n `8`; equity avg `0.0354` n `212`; fx avg `0.0023` n `6`; index avg `0.0064` n `27`; metal avg `0.0058` n `21`; unknown avg `2.1378` n `1507`
- 1h: commodity avg `-0.0326` n `13`; crypto_alt avg `0.5384` n `240`; crypto_major avg `0.3148` n `8`; equity avg `0.0739` n `212`; fx avg `0.0169` n `6`; index avg `0.0145` n `27`; metal avg `0.048` n `21`; unknown avg `0.6967` n `1479`
- 4h: commodity avg `0.0125` n `13`; crypto_alt avg `0.0689` n `240`; crypto_major avg `-0.4129` n `8`; equity avg `0.1398` n `212`; fx avg `0.0319` n `6`; index avg `0.0127` n `27`; metal avg `-0.0538` n `21`; unknown avg `0.2551` n `1384`
- 24h: commodity avg `0.4757` n `13`; crypto_alt avg `-2.0276` n `240`; crypto_major avg `-2.1494` n `8`; equity avg `-1.3964` n `212`; fx avg `-0.0279` n `6`; index avg `-0.1676` n `27`; metal avg `0.3681` n `21`; unknown avg `0.3848` n `1071`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1275`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
