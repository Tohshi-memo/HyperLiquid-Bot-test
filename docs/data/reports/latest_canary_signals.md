# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T03:07:28.410258+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `0.1433` n `239`; crypto_major avg `0.0886` n `8`; equity avg `0.078` n `168`; fx avg `0.0071` n `6`; index avg `0.0062` n `27`; metal avg `0.0061` n `20`; unknown avg `0.4496` n `1250`
- 1h: commodity avg `-0.0081` n `13`; crypto_alt avg `-0.2051` n `239`; crypto_major avg `-0.0379` n `8`; equity avg `0.1362` n `168`; fx avg `0.0036` n `6`; index avg `0.0134` n `27`; metal avg `-0.0092` n `20`; unknown avg `0.5348` n `1254`
- 4h: commodity avg `-0.0763` n `13`; crypto_alt avg `-0.1974` n `239`; crypto_major avg `-0.1794` n `8`; equity avg `0.3538` n `168`; fx avg `0.008` n `6`; index avg `0.0342` n `27`; metal avg `0.0145` n `20`; unknown avg `1.2076` n `1242`
- 24h: commodity avg `0.067` n `13`; crypto_alt avg `-3.1346` n `239`; crypto_major avg `-1.2475` n `8`; equity avg `0.1102` n `168`; fx avg `0.0135` n `6`; index avg `0.0007` n `27`; metal avg `0.0092` n `20`; unknown avg `1.0103` n `1057`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1516`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
