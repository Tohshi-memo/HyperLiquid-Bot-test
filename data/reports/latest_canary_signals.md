# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T13:07:39.911146+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0292` n `13`; crypto_alt avg `0.0453` n `240`; crypto_major avg `0.1635` n `8`; equity avg `0.0177` n `170`; fx avg `0.0007` n `6`; index avg `0.0021` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.5069` n `1274`
- 1h: commodity avg `0.022` n `13`; crypto_alt avg `0.0742` n `240`; crypto_major avg `-0.0647` n `8`; equity avg `0.0207` n `170`; fx avg `-0.0012` n `6`; index avg `0.0119` n `27`; metal avg `-0.004` n `21`; unknown avg `0.1291` n `1272`
- 4h: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.3327` n `240`; crypto_major avg `-0.0411` n `8`; equity avg `-0.0391` n `170`; fx avg `-0.0043` n `6`; index avg `0.0001` n `27`; metal avg `-0.0052` n `21`; unknown avg `4.2255` n `1218`
- 24h: commodity avg `0.1038` n `13`; crypto_alt avg `4.4346` n `240`; crypto_major avg `5.9849` n `8`; equity avg `2.9722` n `170`; fx avg `-0.0446` n `6`; index avg `0.2181` n `27`; metal avg `0.2543` n `21`; unknown avg `9.3385` n `955`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
