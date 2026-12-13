# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T04:37:26.383416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0129` n `13`; crypto_alt avg `0.0979` n `240`; crypto_major avg `0.177` n `8`; equity avg `0.0193` n `169`; fx avg `0.001` n `6`; index avg `0.0045` n `27`; metal avg `0.0076` n `21`; unknown avg `0.0223` n `1274`
- 1h: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.1839` n `240`; crypto_major avg `0.0173` n `8`; equity avg `-0.0405` n `169`; fx avg `-0.0041` n `6`; index avg `0.0048` n `27`; metal avg `-0.0031` n `21`; unknown avg `-0.3206` n `1246`
- 4h: commodity avg `0.0155` n `13`; crypto_alt avg `0.016` n `240`; crypto_major avg `0.681` n `8`; equity avg `0.1583` n `169`; fx avg `-0.0057` n `6`; index avg `0.0218` n `27`; metal avg `0.0254` n `21`; unknown avg `-0.0307` n `1242`
- 24h: commodity avg `0.0752` n `13`; crypto_alt avg `-0.2055` n `240`; crypto_major avg `0.8242` n `8`; equity avg `0.3279` n `169`; fx avg `0.003` n `6`; index avg `0.0176` n `27`; metal avg `0.0191` n `21`; unknown avg `110.7071` n `1095`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
