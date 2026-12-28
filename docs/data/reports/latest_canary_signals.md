# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T01:22:30.483274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `-0.2658` n `240`; crypto_major avg `-0.4234` n `8`; equity avg `-0.4391` n `206`; fx avg `0.0069` n `6`; index avg `-0.0387` n `27`; metal avg `-0.1324` n `21`; unknown avg `2.6213` n `1371`
- 1h: commodity avg `-0.0863` n `13`; crypto_alt avg `-0.2143` n `240`; crypto_major avg `-0.2364` n `8`; equity avg `-0.3307` n `206`; fx avg `0.0122` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0111` n `21`; unknown avg `-0.0711` n `1339`
- 4h: commodity avg `-0.5769` n `13`; crypto_alt avg `-1.1736` n `240`; crypto_major avg `-0.8222` n `8`; equity avg `-0.6102` n `206`; fx avg `0.0509` n `6`; index avg `-0.082` n `27`; metal avg `-0.2083` n `21`; unknown avg `0.1412` n `1287`
- 24h: commodity avg `-0.5769` n `13`; crypto_alt avg `-1.2154` n `240`; crypto_major avg `-0.686` n `8`; equity avg `-0.547` n `206`; fx avg `0.0541` n `6`; index avg `-0.0646` n `27`; metal avg `-0.121` n `21`; unknown avg `172.1517` n `1003`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
