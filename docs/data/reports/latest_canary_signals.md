# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T07:52:29.176663+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.1201` n `240`; crypto_major avg `0.0938` n `8`; equity avg `-0.0136` n `169`; fx avg `-0.0023` n `6`; index avg `0.0026` n `27`; metal avg `-0.0023` n `21`; unknown avg `-0.0654` n `1276`
- 1h: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.2068` n `240`; crypto_major avg `0.3175` n `8`; equity avg `0.0617` n `169`; fx avg `-0.0041` n `6`; index avg `0.0032` n `27`; metal avg `0.0063` n `21`; unknown avg `-0.3621` n `1264`
- 4h: commodity avg `0.0089` n `13`; crypto_alt avg `0.7122` n `240`; crypto_major avg `1.3475` n `8`; equity avg `0.4177` n `169`; fx avg `-0.0008` n `6`; index avg `0.0483` n `27`; metal avg `0.0126` n `21`; unknown avg `164.7148` n `1216`
- 24h: commodity avg `0.1181` n `13`; crypto_alt avg `0.9364` n `240`; crypto_major avg `1.9406` n `8`; equity avg `0.7365` n `169`; fx avg `0.0094` n `6`; index avg `0.0519` n `27`; metal avg `0.0321` n `21`; unknown avg `112.0425` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
