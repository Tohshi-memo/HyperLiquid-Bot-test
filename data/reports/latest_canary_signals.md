# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T09:07:26.314387+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0226` n `13`; crypto_alt avg `-0.0151` n `240`; crypto_major avg `0.0887` n `8`; equity avg `0.0137` n `212`; fx avg `-0.0011` n `6`; index avg `-0.0035` n `27`; metal avg `0.0041` n `21`; unknown avg `0.0473` n `1471`
- 1h: commodity avg `0.0082` n `13`; crypto_alt avg `-0.1777` n `240`; crypto_major avg `0.1265` n `8`; equity avg `-0.0078` n `212`; fx avg `0.0014` n `6`; index avg `-0.0043` n `27`; metal avg `0.0092` n `21`; unknown avg `-0.2012` n `1459`
- 4h: commodity avg `0.0186` n `13`; crypto_alt avg `0.4165` n `240`; crypto_major avg `0.4914` n `8`; equity avg `-0.0086` n `212`; fx avg `-0.0068` n `6`; index avg `-0.0013` n `27`; metal avg `0.0039` n `21`; unknown avg `-0.4616` n `1393`
- 24h: commodity avg `0.1074` n `13`; crypto_alt avg `-1.7051` n `240`; crypto_major avg `-1.6347` n `8`; equity avg `-0.5166` n `212`; fx avg `-0.0485` n `6`; index avg `-0.0565` n `27`; metal avg `0.0048` n `21`; unknown avg `0.1168` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1485`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
