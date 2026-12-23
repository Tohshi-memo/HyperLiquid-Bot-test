# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T07:22:26.534315+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0108` n `13`; crypto_alt avg `0.4842` n `240`; crypto_major avg `0.4179` n `8`; equity avg `0.3375` n `188`; fx avg `0.0025` n `6`; index avg `0.0275` n `27`; metal avg `0.0388` n `21`; unknown avg `0.0909` n `1374`
- 1h: commodity avg `-0.1781` n `13`; crypto_alt avg `0.4238` n `240`; crypto_major avg `0.5382` n `8`; equity avg `0.5207` n `188`; fx avg `0.0297` n `6`; index avg `0.0575` n `27`; metal avg `0.134` n `21`; unknown avg `0.5753` n `1344`
- 4h: commodity avg `-0.2757` n `13`; crypto_alt avg `0.42` n `240`; crypto_major avg `0.6306` n `8`; equity avg `0.446` n `188`; fx avg `0.001` n `6`; index avg `0.0497` n `27`; metal avg `-0.0604` n `21`; unknown avg `0.2113` n `1314`
- 24h: commodity avg `0.126` n `13`; crypto_alt avg `2.3537` n `240`; crypto_major avg `4.1235` n `8`; equity avg `-0.4392` n `188`; fx avg `0.0024` n `6`; index avg `0.013` n `27`; metal avg `-0.0268` n `21`; unknown avg `3.9823` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
