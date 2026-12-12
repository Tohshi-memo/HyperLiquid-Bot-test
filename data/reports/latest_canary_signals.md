# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T09:22:24.884667+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `-0.092` n `240`; crypto_major avg `-0.1728` n `8`; equity avg `0.0011` n `169`; fx avg `-0.0006` n `6`; index avg `0.0011` n `27`; metal avg `-0.0049` n `21`; unknown avg `0.5251` n `1277`
- 1h: commodity avg `-0.0262` n `13`; crypto_alt avg `-0.2289` n `240`; crypto_major avg `-0.0953` n `8`; equity avg `0.0107` n `169`; fx avg `0.0054` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0072` n `21`; unknown avg `0.5075` n `1257`
- 4h: commodity avg `-0.1243` n `13`; crypto_alt avg `-0.5187` n `240`; crypto_major avg `-0.0222` n `8`; equity avg `0.0765` n `169`; fx avg `-0.0023` n `6`; index avg `0.0096` n `27`; metal avg `-0.0185` n `21`; unknown avg `0.2623` n `1197`
- 24h: commodity avg `-0.859` n `13`; crypto_alt avg `1.0832` n `240`; crypto_major avg `1.308` n `8`; equity avg `1.8755` n `169`; fx avg `-0.1356` n `6`; index avg `0.2752` n `27`; metal avg `0.0568` n `21`; unknown avg `1.756` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.17`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
