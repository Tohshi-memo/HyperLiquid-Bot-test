# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T11:07:34.668067+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `0.1412` n `240`; crypto_major avg `0.1709` n `8`; equity avg `0.0015` n `212`; fx avg `-0.0047` n `6`; index avg `0.0001` n `27`; metal avg `0.0106` n `21`; unknown avg `0.1592` n `1479`
- 1h: commodity avg `-0.0175` n `13`; crypto_alt avg `0.4476` n `240`; crypto_major avg `0.2404` n `8`; equity avg `0.0033` n `212`; fx avg `-0.0095` n `6`; index avg `0.0019` n `27`; metal avg `0.0161` n `21`; unknown avg `0.5162` n `1481`
- 4h: commodity avg `-0.0489` n `13`; crypto_alt avg `0.4703` n `240`; crypto_major avg `0.84` n `8`; equity avg `-0.0403` n `212`; fx avg `-0.0096` n `6`; index avg `-0.0008` n `27`; metal avg `0.0154` n `21`; unknown avg `2.926` n `1419`
- 24h: commodity avg `-0.0778` n `13`; crypto_alt avg `-0.7448` n `240`; crypto_major avg `-0.9961` n `8`; equity avg `-0.7216` n `212`; fx avg `-0.057` n `6`; index avg `-0.0805` n `27`; metal avg `0.197` n `21`; unknown avg `-0.1046` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
