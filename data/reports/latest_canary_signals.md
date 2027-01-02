# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T18:08:01.679285+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.06` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0755` n `13`; crypto_alt avg `0.0949` n `240`; crypto_major avg `0.1681` n `8`; equity avg `-0.0177` n `212`; fx avg `0.0054` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0175` n `21`; unknown avg `-0.3127` n `1512`
- 1h: commodity avg `-0.2521` n `13`; crypto_alt avg `1.263` n `240`; crypto_major avg `1.0919` n `8`; equity avg `0.3134` n `212`; fx avg `0.0051` n `6`; index avg `0.0315` n `27`; metal avg `0.0324` n `21`; unknown avg `7.2806` n `1488`
- 4h: commodity avg `-0.4244` n `13`; crypto_alt avg `0.7048` n `240`; crypto_major avg `0.7287` n `8`; equity avg `0.0106` n `212`; fx avg `0.0004` n `6`; index avg `-0.0203` n `27`; metal avg `-0.0392` n `21`; unknown avg `5.7782` n `1466`
- 24h: commodity avg `2.3023` n `13`; crypto_alt avg `-4.5599` n `240`; crypto_major avg `-4.1246` n `8`; equity avg `-2.2399` n `212`; fx avg `-0.0507` n `6`; index avg `-0.327` n `27`; metal avg `-0.2136` n `21`; unknown avg `161.9042` n `1021`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2273`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1752`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1516`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1385`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
