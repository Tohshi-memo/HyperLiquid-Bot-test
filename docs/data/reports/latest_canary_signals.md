# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T02:22:37.262615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.018` n `13`; crypto_alt avg `0.0724` n `240`; crypto_major avg `-0.0013` n `8`; equity avg `0.0026` n `212`; fx avg `-0.0047` n `6`; index avg `-0.0005` n `27`; metal avg `0.0125` n `21`; unknown avg `0.3675` n `1503`
- 1h: commodity avg `-0.0083` n `13`; crypto_alt avg `0.1167` n `240`; crypto_major avg `0.1747` n `8`; equity avg `0.0874` n `212`; fx avg `0.0085` n `6`; index avg `0.0081` n `27`; metal avg `-0.0278` n `21`; unknown avg `1.0275` n `1481`
- 4h: commodity avg `0.018` n `13`; crypto_alt avg `-0.1063` n `240`; crypto_major avg `-0.7111` n `8`; equity avg `0.0279` n `212`; fx avg `0.0241` n `6`; index avg `0.0002` n `27`; metal avg `-0.0951` n `21`; unknown avg `0.6142` n `1384`
- 24h: commodity avg `0.5255` n `13`; crypto_alt avg `-2.0804` n `240`; crypto_major avg `-2.002` n `8`; equity avg `-1.2169` n `212`; fx avg `-0.0201` n `6`; index avg `-0.1349` n `27`; metal avg `1.0644` n `21`; unknown avg `0.2859` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
