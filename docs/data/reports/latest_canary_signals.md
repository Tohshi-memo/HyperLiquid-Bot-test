# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T00:52:26.168200+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.005` n `13`; crypto_alt avg `-0.3134` n `240`; crypto_major avg `-0.1908` n `8`; equity avg `0.0149` n `169`; fx avg `0.0037` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0055` n `21`; unknown avg `0.043` n `1269`
- 1h: commodity avg `0.0164` n `13`; crypto_alt avg `0.0146` n `240`; crypto_major avg `0.4936` n `8`; equity avg `0.0841` n `169`; fx avg `-0.0161` n `6`; index avg `-0.0023` n `27`; metal avg `0.0256` n `21`; unknown avg `0.5741` n `1243`
- 4h: commodity avg `0.0358` n `13`; crypto_alt avg `1.2182` n `240`; crypto_major avg `0.6921` n `8`; equity avg `0.0894` n `169`; fx avg `0.0334` n `6`; index avg `-0.0973` n `27`; metal avg `0.0049` n `21`; unknown avg `166.1435` n `1203`
- 24h: commodity avg `0.008` n `13`; crypto_alt avg `1.4143` n `240`; crypto_major avg `-1.4705` n `8`; equity avg `0.546` n `169`; fx avg `0.0543` n `6`; index avg `-0.0373` n `27`; metal avg `0.007` n `21`; unknown avg `249.0443` n `1050`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
