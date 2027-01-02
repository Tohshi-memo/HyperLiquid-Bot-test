# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T22:22:27.851220+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.46` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0672` n `13`; crypto_alt avg `0.0167` n `240`; crypto_major avg `0.0459` n `8`; equity avg `0.0236` n `212`; fx avg `-0.0008` n `6`; index avg `0.0044` n `27`; metal avg `0.0057` n `21`; unknown avg `0.7547` n `1562`
- 1h: commodity avg `0.2404` n `13`; crypto_alt avg `0.1614` n `240`; crypto_major avg `0.317` n `8`; equity avg `0.0219` n `212`; fx avg `-0.0027` n `6`; index avg `0.0035` n `27`; metal avg `0.0247` n `21`; unknown avg `1.4424` n `1500`
- 4h: commodity avg `0.3011` n `13`; crypto_alt avg `-0.5378` n `240`; crypto_major avg `-0.1748` n `8`; equity avg `0.0549` n `212`; fx avg `-0.0063` n `6`; index avg `0.0165` n `27`; metal avg `0.0103` n `21`; unknown avg `0.183` n `1296`
- 24h: commodity avg `2.1239` n `13`; crypto_alt avg `-2.7094` n `240`; crypto_major avg `-1.5804` n `8`; equity avg `-1.7574` n `212`; fx avg `-0.0423` n `6`; index avg `-0.2615` n `27`; metal avg `-0.1561` n `21`; unknown avg `155.8701` n `1049`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2268`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1707`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1517`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1441`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
