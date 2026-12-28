# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T06:37:42.057584+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.68` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `-0.0821` n `240`; crypto_major avg `-0.156` n `8`; equity avg `0.004` n `206`; fx avg `0.0154` n `6`; index avg `0.003` n `27`; metal avg `-0.0247` n `21`; unknown avg `0.1278` n `1378`
- 1h: commodity avg `-0.0237` n `13`; crypto_alt avg `-0.0925` n `240`; crypto_major avg `-0.0037` n `8`; equity avg `-0.1086` n `206`; fx avg `0.0317` n `6`; index avg `0.016` n `27`; metal avg `0.0918` n `21`; unknown avg `44.9048` n `1336`
- 4h: commodity avg `-0.0435` n `13`; crypto_alt avg `-0.7287` n `240`; crypto_major avg `-0.5445` n `8`; equity avg `-0.9973` n `206`; fx avg `0.0427` n `6`; index avg `-0.0467` n `27`; metal avg `0.0683` n `21`; unknown avg `1.317` n `1288`
- 24h: commodity avg `-0.3876` n `13`; crypto_alt avg `-2.6801` n `240`; crypto_major avg `-1.7788` n `8`; equity avg `-1.6551` n `206`; fx avg `0.0604` n `6`; index avg `-0.1149` n `27`; metal avg `-0.2404` n `21`; unknown avg `159.0558` n `1095`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
