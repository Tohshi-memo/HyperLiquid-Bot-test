# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T09:07:27.067479+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.006` n `13`; crypto_alt avg `-0.2335` n `239`; crypto_major avg `-0.2288` n `8`; equity avg `-0.0312` n `168`; fx avg `-0.0029` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0126` n `20`; unknown avg `-0.2714` n `1252`
- 1h: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.6222` n `239`; crypto_major avg `-1.0288` n `8`; equity avg `-0.3515` n `168`; fx avg `-0.0108` n `6`; index avg `-0.0289` n `27`; metal avg `-0.0545` n `20`; unknown avg `46.9679` n `1242`
- 4h: commodity avg `-0.0659` n `13`; crypto_alt avg `-1.1584` n `239`; crypto_major avg `-0.8808` n `8`; equity avg `-0.2683` n `168`; fx avg `0.001` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0917` n `20`; unknown avg `0.9114` n `1202`
- 24h: commodity avg `0.0607` n `13`; crypto_alt avg `-2.9923` n `239`; crypto_major avg `-1.4722` n `8`; equity avg `0.2029` n `168`; fx avg `-0.0043` n `6`; index avg `0.052` n `27`; metal avg `-0.0408` n `20`; unknown avg `281.7218` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0564`, n `668`, weak_sample_signal
