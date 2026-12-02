# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T18:24:13.049312+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0413` n `13`; crypto_alt avg `-0.2889` n `240`; crypto_major avg `-0.0518` n `8`; equity avg `0.0965` n `168`; fx avg `0.0109` n `6`; index avg `0.0026` n `27`; metal avg `-0.0232` n `21`; unknown avg `0.0645` n `1265`
- 1h: commodity avg `0.0124` n `13`; crypto_alt avg `-0.243` n `240`; crypto_major avg `0.1034` n `8`; equity avg `0.4518` n `168`; fx avg `0.0142` n `6`; index avg `0.0543` n `27`; metal avg `0.1355` n `21`; unknown avg `5.0723` n `1259`
- 4h: commodity avg `-0.1978` n `13`; crypto_alt avg `-0.3569` n `240`; crypto_major avg `-0.0023` n `8`; equity avg `1.3076` n `168`; fx avg `-0.0736` n `6`; index avg `0.0773` n `27`; metal avg `0.1088` n `21`; unknown avg `9.0772` n `1241`
- 24h: commodity avg `0.0521` n `13`; crypto_alt avg `-0.9124` n `240`; crypto_major avg `-1.0406` n `8`; equity avg `0.0127` n `168`; fx avg `-0.0434` n `6`; index avg `0.0311` n `27`; metal avg `0.8168` n `21`; unknown avg `9.2609` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0546`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0472`, n `668`, weak_sample_signal
