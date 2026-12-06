# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T20:37:37.282179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0035` n `13`; crypto_alt avg `0.1683` n `240`; crypto_major avg `0.2491` n `8`; equity avg `-0.1621` n `169`; fx avg `0.0023` n `6`; index avg `-0.0182` n `27`; metal avg `0.0099` n `21`; unknown avg `0.3913` n `1271`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `0.6281` n `240`; crypto_major avg `0.9198` n `8`; equity avg `-0.0661` n `169`; fx avg `-0.0004` n `6`; index avg `-0.0039` n `27`; metal avg `0.0013` n `21`; unknown avg `44.4373` n `1235`
- 4h: commodity avg `-0.0646` n `13`; crypto_alt avg `-0.5877` n `240`; crypto_major avg `-0.1167` n `8`; equity avg `0.1441` n `169`; fx avg `0.0247` n `6`; index avg `-0.0037` n `27`; metal avg `0.0272` n `21`; unknown avg `2.5476` n `1193`
- 24h: commodity avg `0.0924` n `13`; crypto_alt avg `5.7019` n `240`; crypto_major avg `7.6762` n `8`; equity avg `1.8751` n `169`; fx avg `0.0703` n `6`; index avg `0.1385` n `27`; metal avg `0.1787` n `21`; unknown avg `77.2434` n `1067`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1372`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
