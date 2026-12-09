# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T02:37:24.677677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.9` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0215` n `13`; crypto_alt avg `-0.4698` n `240`; crypto_major avg `-0.5112` n `8`; equity avg `-0.354` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0249` n `27`; metal avg `-0.1019` n `21`; unknown avg `1.2154` n `1274`
- 1h: commodity avg `-0.0464` n `13`; crypto_alt avg `-0.4456` n `240`; crypto_major avg `-0.5186` n `8`; equity avg `-0.2186` n `169`; fx avg `0.0147` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0043` n `21`; unknown avg `4.4595` n `1260`
- 4h: commodity avg `-0.0547` n `13`; crypto_alt avg `-0.9408` n `240`; crypto_major avg `-0.9894` n `8`; equity avg `-0.9022` n `169`; fx avg `0.0375` n `6`; index avg `-0.0673` n `27`; metal avg `-0.1624` n `21`; unknown avg `5.1675` n `1196`
- 24h: commodity avg `0.2753` n `13`; crypto_alt avg `-0.8436` n `240`; crypto_major avg `-0.7367` n `8`; equity avg `-1.4113` n `169`; fx avg `0.1393` n `6`; index avg `-0.0571` n `27`; metal avg `-0.583` n `21`; unknown avg `0.5384` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
