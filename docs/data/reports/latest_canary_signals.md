# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T11:52:35.128737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0749` n `13`; crypto_alt avg `0.066` n `239`; crypto_major avg `-0.1356` n `8`; equity avg `-0.0058` n `168`; fx avg `0.0023` n `6`; index avg `0.0025` n `27`; metal avg `-0.0387` n `21`; unknown avg `1.5236` n `1267`
- 1h: commodity avg `0.0281` n `13`; crypto_alt avg `0.1862` n `239`; crypto_major avg `-0.0152` n `8`; equity avg `0.4603` n `168`; fx avg `-0.0096` n `6`; index avg `0.0499` n `27`; metal avg `0.0816` n `21`; unknown avg `0.0121` n `1259`
- 4h: commodity avg `0.0387` n `13`; crypto_alt avg `0.4726` n `239`; crypto_major avg `0.6243` n `8`; equity avg `1.7724` n `168`; fx avg `0.056` n `6`; index avg `0.1317` n `27`; metal avg `0.2002` n `21`; unknown avg `7.152` n `1239`
- 24h: commodity avg `-0.0664` n `13`; crypto_alt avg `2.927` n `239`; crypto_major avg `2.8871` n `8`; equity avg `3.3381` n `168`; fx avg `0.0253` n `6`; index avg `0.2689` n `27`; metal avg `0.1836` n `21`; unknown avg `1.557` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
