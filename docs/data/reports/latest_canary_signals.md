# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T05:22:31.469165+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0839` n `13`; crypto_alt avg `0.9231` n `240`; crypto_major avg `0.7644` n `8`; equity avg `0.3091` n `206`; fx avg `0.0052` n `6`; index avg `0.0162` n `27`; metal avg `0.05` n `21`; unknown avg `9.3212` n `1510`
- 1h: commodity avg `0.1244` n `13`; crypto_alt avg `1.7782` n `240`; crypto_major avg `1.327` n `8`; equity avg `0.5728` n `206`; fx avg `-0.0195` n `6`; index avg `0.0367` n `27`; metal avg `0.2079` n `21`; unknown avg `11.0997` n `1478`
- 4h: commodity avg `0.0302` n `13`; crypto_alt avg `1.7291` n `240`; crypto_major avg `1.1744` n `8`; equity avg `0.5716` n `206`; fx avg `-0.0261` n `6`; index avg `0.0636` n `27`; metal avg `0.2547` n `21`; unknown avg `382.2304` n `1454`
- 24h: commodity avg `-0.589` n `13`; crypto_alt avg `0.8622` n `240`; crypto_major avg `-1.2487` n `8`; equity avg `-1.0753` n `206`; fx avg `-0.089` n `6`; index avg `-0.0487` n `27`; metal avg `-0.3475` n `21`; unknown avg `5.0884` n `1082`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1566`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1415`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
