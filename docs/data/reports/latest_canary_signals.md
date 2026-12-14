# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T03:52:25.482446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0468` n `13`; crypto_alt avg `0.2742` n `240`; crypto_major avg `0.2785` n `8`; equity avg `0.1492` n `169`; fx avg `0.0046` n `6`; index avg `0.0281` n `27`; metal avg `0.0245` n `21`; unknown avg `0.2214` n `1277`
- 1h: commodity avg `0.0697` n `13`; crypto_alt avg `-0.2631` n `240`; crypto_major avg `-0.4501` n `8`; equity avg `-0.274` n `169`; fx avg `0.0152` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0813` n `21`; unknown avg `0.5448` n `1259`
- 4h: commodity avg `0.2052` n `13`; crypto_alt avg `0.7637` n `240`; crypto_major avg `-0.0411` n `8`; equity avg `-0.3469` n `169`; fx avg `-0.0772` n `6`; index avg `0.011` n `27`; metal avg `-0.3228` n `21`; unknown avg `3.05` n `1235`
- 24h: commodity avg `0.2251` n `13`; crypto_alt avg `0.3041` n `240`; crypto_major avg `-0.033` n `8`; equity avg `-0.4387` n `169`; fx avg `-0.049` n `6`; index avg `0.0274` n `27`; metal avg `-0.2891` n `21`; unknown avg `0.3691` n `1034`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1578`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
