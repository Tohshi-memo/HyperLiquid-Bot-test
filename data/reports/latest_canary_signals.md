# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T02:07:26.687463+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0215` n `13`; crypto_alt avg `-0.1737` n `239`; crypto_major avg `-0.1993` n `8`; equity avg `-0.3305` n `168`; fx avg `-0.0407` n `6`; index avg `-0.0283` n `27`; metal avg `-0.052` n `21`; unknown avg `0.0634` n `1253`
- 1h: commodity avg `0.2013` n `13`; crypto_alt avg `-0.2973` n `239`; crypto_major avg `-0.4904` n `8`; equity avg `-0.9283` n `168`; fx avg `-0.0243` n `6`; index avg `-0.0536` n `27`; metal avg `-0.1358` n `21`; unknown avg `2.0246` n `1249`
- 4h: commodity avg `-0.0161` n `13`; crypto_alt avg `0.4076` n `239`; crypto_major avg `0.5393` n `8`; equity avg `0.1859` n `168`; fx avg `-0.0682` n `6`; index avg `0.0539` n `27`; metal avg `0.1017` n `21`; unknown avg `566.9086` n `1163`
- 24h: commodity avg `-0.0866` n `13`; crypto_alt avg `-0.0459` n `239`; crypto_major avg `0.7904` n `8`; equity avg `1.0891` n `168`; fx avg `-0.0182` n `6`; index avg `0.1699` n `27`; metal avg `0.0238` n `20`; unknown avg `233.507` n `980`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
