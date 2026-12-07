# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T01:29:16.874061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0994` n `13`; crypto_alt avg `0.5196` n `240`; crypto_major avg `0.2653` n `8`; equity avg `0.6607` n `169`; fx avg `-0.016` n `6`; index avg `0.0846` n `27`; metal avg `0.0338` n `21`; unknown avg `0.3335` n `1259`
- 1h: commodity avg `0.0981` n `13`; crypto_alt avg `-0.2188` n `240`; crypto_major avg `-0.8415` n `8`; equity avg `-1.1816` n `169`; fx avg `-0.0081` n `6`; index avg `-0.1589` n `27`; metal avg `-0.2773` n `21`; unknown avg `0.3887` n `1247`
- 4h: commodity avg `-0.037` n `13`; crypto_alt avg `-0.2808` n `240`; crypto_major avg `-1.1462` n `8`; equity avg `-1.4629` n `169`; fx avg `-0.0625` n `6`; index avg `-0.1756` n `27`; metal avg `0.0081` n `21`; unknown avg `138.8051` n `1203`
- 24h: commodity avg `0.0453` n `13`; crypto_alt avg `3.6848` n `240`; crypto_major avg `4.6727` n `8`; equity avg `-0.1533` n `169`; fx avg `-0.0415` n `6`; index avg `0.0068` n `27`; metal avg `0.1518` n `21`; unknown avg `65.475` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.151`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1403`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
