# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T20:22:57.424845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `-0.0841` n `240`; crypto_major avg `-0.0271` n `8`; equity avg `0.1039` n `196`; fx avg `0.0097` n `6`; index avg `0.0142` n `27`; metal avg `0.055` n `21`; unknown avg `-0.0639` n `1366`
- 1h: commodity avg `0.1317` n `13`; crypto_alt avg `0.2765` n `240`; crypto_major avg `0.1388` n `8`; equity avg `0.3266` n `196`; fx avg `0.0061` n `6`; index avg `0.0381` n `27`; metal avg `0.0892` n `21`; unknown avg `0.0378` n `1332`
- 4h: commodity avg `0.0077` n `13`; crypto_alt avg `0.804` n `240`; crypto_major avg `1.1207` n `8`; equity avg `1.1491` n `196`; fx avg `-0.0076` n `6`; index avg `0.1056` n `27`; metal avg `0.3091` n `21`; unknown avg `2.2984` n `1330`
- 24h: commodity avg `-0.7414` n `13`; crypto_alt avg `2.1849` n `240`; crypto_major avg `2.3177` n `8`; equity avg `1.9082` n `194`; fx avg `-0.065` n `6`; index avg `0.187` n `27`; metal avg `0.4007` n `21`; unknown avg `4.3183` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
