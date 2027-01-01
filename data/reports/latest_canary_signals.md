# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T14:07:41.458787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.122` n `240`; crypto_major avg `-0.1093` n `8`; equity avg `-0.0838` n `212`; fx avg `0.0107` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0096` n `21`; unknown avg `0.19` n `1477`
- 1h: commodity avg `-0.0535` n `13`; crypto_alt avg `0.1892` n `240`; crypto_major avg `0.1672` n `8`; equity avg `-0.0828` n `212`; fx avg `0.0065` n `6`; index avg `-0.0072` n `27`; metal avg `-0.0175` n `21`; unknown avg `1.1628` n `1479`
- 4h: commodity avg `-0.0925` n `13`; crypto_alt avg `1.0002` n `240`; crypto_major avg `0.3734` n `8`; equity avg `-0.0322` n `212`; fx avg `0.0034` n `6`; index avg `0.0054` n `27`; metal avg `-0.0196` n `21`; unknown avg `27.6815` n `1461`
- 24h: commodity avg `0.2265` n `13`; crypto_alt avg `-0.4697` n `240`; crypto_major avg `-1.3438` n `8`; equity avg `-0.5302` n `212`; fx avg `-0.0241` n `6`; index avg `-0.0689` n `27`; metal avg `-0.1882` n `21`; unknown avg `-0.1779` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.15`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
