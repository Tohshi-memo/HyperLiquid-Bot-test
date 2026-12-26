# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T09:07:33.219577+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `-0.0181` n `240`; crypto_major avg `0.0209` n `8`; equity avg `0.0233` n `198`; fx avg `-0.0044` n `6`; index avg `0.0019` n `27`; metal avg `0.0036` n `21`; unknown avg `0.1998` n `1356`
- 1h: commodity avg `-0.039` n `13`; crypto_alt avg `0.0879` n `240`; crypto_major avg `0.024` n `8`; equity avg `0.0316` n `198`; fx avg `-0.0057` n `6`; index avg `0.0044` n `27`; metal avg `0.0096` n `21`; unknown avg `-0.3153` n `1358`
- 4h: commodity avg `-0.0391` n `13`; crypto_alt avg `-0.2008` n `240`; crypto_major avg `0.3262` n `8`; equity avg `0.1007` n `198`; fx avg `-0.0095` n `6`; index avg `0.004` n `27`; metal avg `0.0118` n `21`; unknown avg `-0.3675` n `1264`
- 24h: commodity avg `0.0534` n `13`; crypto_alt avg `-1.1488` n `240`; crypto_major avg `-1.6771` n `8`; equity avg `-0.1392` n `198`; fx avg `-0.0073` n `6`; index avg `-0.0086` n `27`; metal avg `0.0378` n `21`; unknown avg `8.2241` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
