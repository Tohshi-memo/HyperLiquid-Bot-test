# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T18:52:32.730485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0805` n `13`; crypto_alt avg `0.2157` n `239`; crypto_major avg `0.2453` n `8`; equity avg `0.0978` n `168`; fx avg `0.0002` n `6`; index avg `0.0112` n `27`; metal avg `0.0031` n `21`; unknown avg `5.0986` n `1267`
- 1h: commodity avg `-0.1964` n `13`; crypto_alt avg `0.0494` n `239`; crypto_major avg `-0.262` n `8`; equity avg `-0.0113` n `168`; fx avg `0.0119` n `6`; index avg `0.0076` n `27`; metal avg `-0.0406` n `21`; unknown avg `-0.1401` n `1261`
- 4h: commodity avg `-0.357` n `13`; crypto_alt avg `0.45` n `239`; crypto_major avg `0.166` n `8`; equity avg `0.5158` n `168`; fx avg `-0.0344` n `6`; index avg `0.0893` n `27`; metal avg `0.0406` n `21`; unknown avg `2.6254` n `1251`
- 24h: commodity avg `-0.3616` n `13`; crypto_alt avg `-1.1706` n `239`; crypto_major avg `-1.8694` n `8`; equity avg `1.9496` n `168`; fx avg `-0.2717` n `6`; index avg `0.2292` n `27`; metal avg `-0.4334` n `20`; unknown avg `101.9391` n `1025`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0497`, n `668`, weak_sample_signal
