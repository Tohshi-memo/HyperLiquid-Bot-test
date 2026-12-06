# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T02:22:25.733331+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0041` n `13`; crypto_alt avg `-0.2346` n `240`; crypto_major avg `-0.3009` n `8`; equity avg `-0.1602` n `169`; fx avg `0.0053` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0152` n `21`; unknown avg `-0.1641` n `1269`
- 1h: commodity avg `0.0256` n `13`; crypto_alt avg `-0.1988` n `240`; crypto_major avg `0.2845` n `8`; equity avg `-0.3288` n `169`; fx avg `0.0169` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0148` n `21`; unknown avg `0.2113` n `1257`
- 4h: commodity avg `0.0258` n `13`; crypto_alt avg `0.042` n `240`; crypto_major avg `0.8573` n `8`; equity avg `-0.2077` n `169`; fx avg `0.0323` n `6`; index avg `-0.1024` n `27`; metal avg `-0.0285` n `21`; unknown avg `4.0289` n `1231`
- 24h: commodity avg `0.047` n `13`; crypto_alt avg `1.758` n `240`; crypto_major avg `0.7447` n `8`; equity avg `0.1261` n `169`; fx avg `0.0308` n `6`; index avg `-0.0805` n `27`; metal avg `-0.0728` n `21`; unknown avg `248.4256` n `1052`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
