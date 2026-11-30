# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T11:37:26.457347+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.039` n `13`; crypto_alt avg `-0.1187` n `239`; crypto_major avg `-0.2375` n `8`; equity avg `-0.1182` n `168`; fx avg `0.0017` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.3289` n `1265`
- 1h: commodity avg `-0.0805` n `13`; crypto_alt avg `-0.1208` n `239`; crypto_major avg `-0.1837` n `8`; equity avg `0.027` n `168`; fx avg `-0.0028` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0458` n `21`; unknown avg `143.4012` n `1213`
- 4h: commodity avg `-0.0171` n `13`; crypto_alt avg `0.1403` n `239`; crypto_major avg `-0.1915` n `8`; equity avg `-0.0704` n `168`; fx avg `-0.0375` n `6`; index avg `-0.0274` n `27`; metal avg `-0.1093` n `21`; unknown avg `148.6752` n `1169`
- 24h: commodity avg `0.0694` n `13`; crypto_alt avg `2.3549` n `239`; crypto_major avg `2.1881` n `8`; equity avg `2.5014` n `168`; fx avg `-0.1313` n `6`; index avg `0.3461` n `27`; metal avg `0.0036` n `20`; unknown avg `6.3602` n `1022`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1449`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
