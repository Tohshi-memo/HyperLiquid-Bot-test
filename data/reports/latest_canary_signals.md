# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T14:07:32.106143+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `78.0` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.0826` n `240`; crypto_major avg `-0.1392` n `8`; equity avg `-0.044` n `169`; fx avg `-0.0009` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.7955` n `1263`
- 1h: commodity avg `0.0117` n `13`; crypto_alt avg `0.0753` n `240`; crypto_major avg `0.1215` n `8`; equity avg `0.0198` n `169`; fx avg `0.0083` n `6`; index avg `0.0007` n `27`; metal avg `-0.0092` n `21`; unknown avg `0.0941` n `1263`
- 4h: commodity avg `-0.0077` n `13`; crypto_alt avg `-0.124` n `240`; crypto_major avg `-0.2977` n `8`; equity avg `-0.1082` n `169`; fx avg `0.0069` n `6`; index avg `-0.01` n `27`; metal avg `0.0089` n `21`; unknown avg `65.9676` n `1218`
- 24h: commodity avg `0.0421` n `13`; crypto_alt avg `0.626` n `240`; crypto_major avg `0.131` n `8`; equity avg `0.1866` n `169`; fx avg `0.013` n `6`; index avg `0.0177` n `27`; metal avg `0.0385` n `21`; unknown avg `3.9498` n `1103`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
