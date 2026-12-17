# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T16:22:40.204048+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0231` n `13`; crypto_alt avg `0.1666` n `240`; crypto_major avg `0.1837` n `8`; equity avg `0.295` n `170`; fx avg `0.0166` n `6`; index avg `0.0349` n `27`; metal avg `0.0214` n `21`; unknown avg `-0.3418` n `1278`
- 1h: commodity avg `0.0657` n `13`; crypto_alt avg `0.1704` n `240`; crypto_major avg `0.2797` n `8`; equity avg `0.7294` n `170`; fx avg `0.0419` n `6`; index avg `0.0724` n `27`; metal avg `0.0882` n `21`; unknown avg `-0.7333` n `1250`
- 4h: commodity avg `-0.1364` n `13`; crypto_alt avg `0.7727` n `240`; crypto_major avg `0.563` n `8`; equity avg `1.6649` n `170`; fx avg `-0.0249` n `6`; index avg `0.1806` n `27`; metal avg `0.0018` n `21`; unknown avg `-0.3845` n `1248`
- 24h: commodity avg `0.3205` n `13`; crypto_alt avg `5.7415` n `240`; crypto_major avg `6.5897` n `8`; equity avg `7.1662` n `170`; fx avg `-0.1292` n `6`; index avg `0.6632` n `27`; metal avg `0.9789` n `21`; unknown avg `9.6758` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1694`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
