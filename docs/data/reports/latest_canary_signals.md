# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T21:52:32.037885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `-0.205` n `240`; crypto_major avg `-0.1009` n `8`; equity avg `-0.3107` n `168`; fx avg `-0.0112` n `6`; index avg `-0.0215` n `27`; metal avg `-0.0209` n `21`; unknown avg `14.3936` n `1266`
- 1h: commodity avg `0.0217` n `13`; crypto_alt avg `-0.4712` n `240`; crypto_major avg `-0.5032` n `8`; equity avg `-0.5578` n `168`; fx avg `-0.0172` n `6`; index avg `-0.0378` n `27`; metal avg `-0.0646` n `21`; unknown avg `4.5338` n `1230`
- 4h: commodity avg `0.0528` n `13`; crypto_alt avg `-0.5644` n `240`; crypto_major avg `-0.2384` n `8`; equity avg `-0.4687` n `168`; fx avg `0.0162` n `6`; index avg `-0.0005` n `27`; metal avg `-0.012` n `21`; unknown avg `7.0038` n `1210`
- 24h: commodity avg `1.2303` n `13`; crypto_alt avg `2.1394` n `240`; crypto_major avg `2.2241` n `8`; equity avg `2.4463` n `168`; fx avg `0.0921` n `6`; index avg `0.2586` n `27`; metal avg `0.056` n `21`; unknown avg `1.4421` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0545`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0498`, n `668`, weak_sample_signal
