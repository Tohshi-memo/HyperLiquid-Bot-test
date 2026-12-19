# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T22:02:31.085473+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `0.0094` n `240`; crypto_major avg `-0.2406` n `8`; equity avg `-0.0668` n `170`; fx avg `0.002` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0073` n `21`; unknown avg `2.2123` n `1266`
- 1h: commodity avg `0.0098` n `13`; crypto_alt avg `0.5127` n `240`; crypto_major avg `0.1815` n `8`; equity avg `-0.0361` n `170`; fx avg `0.0023` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0055` n `21`; unknown avg `0.2776` n `1266`
- 4h: commodity avg `0.0197` n `13`; crypto_alt avg `0.8255` n `240`; crypto_major avg `0.9701` n `8`; equity avg `0.0522` n `170`; fx avg `0.012` n `6`; index avg `0.0067` n `27`; metal avg `0.013` n `21`; unknown avg `189.6159` n `1110`
- 24h: commodity avg `-0.1097` n `13`; crypto_alt avg `1.689` n `240`; crypto_major avg `2.0625` n `8`; equity avg `0.387` n `170`; fx avg `0.0245` n `6`; index avg `0.0323` n `27`; metal avg `0.0126` n `21`; unknown avg `14.79` n `945`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
