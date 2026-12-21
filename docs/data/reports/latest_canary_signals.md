# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T13:37:32.627613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0365` n `13`; crypto_alt avg `-0.1614` n `240`; crypto_major avg `-0.0913` n `8`; equity avg `-0.0384` n `186`; fx avg `-0.0043` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0351` n `21`; unknown avg `-0.1001` n `1287`
- 1h: commodity avg `0.2333` n `13`; crypto_alt avg `-0.356` n `240`; crypto_major avg `-0.2758` n `8`; equity avg `0.0688` n `186`; fx avg `0.0064` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0471` n `21`; unknown avg `-0.0801` n `1275`
- 4h: commodity avg `0.2637` n `13`; crypto_alt avg `-0.7682` n `240`; crypto_major avg `-0.7519` n `8`; equity avg `-0.7095` n `186`; fx avg `0.0502` n `6`; index avg `-0.0328` n `27`; metal avg `-0.0931` n `21`; unknown avg `0.1094` n `1237`
- 24h: commodity avg `0.0595` n `13`; crypto_alt avg `-4.2782` n `240`; crypto_major avg `-4.2519` n `8`; equity avg `0.4108` n `186`; fx avg `-0.0899` n `6`; index avg `0.078` n `27`; metal avg `-0.1694` n `21`; unknown avg `0.2776` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
