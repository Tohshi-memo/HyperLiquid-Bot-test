# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T22:37:29.609532+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0148` n `13`; crypto_alt avg `-0.0721` n `240`; crypto_major avg `-0.2002` n `8`; equity avg `-0.0519` n `212`; fx avg `-0.0016` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0091` n `21`; unknown avg `4.8631` n `1502`
- 1h: commodity avg `0.0081` n `13`; crypto_alt avg `0.1607` n `240`; crypto_major avg `0.1468` n `8`; equity avg `-0.0571` n `212`; fx avg `0.0078` n `6`; index avg `-0.0003` n `27`; metal avg `0.0174` n `21`; unknown avg `5.4452` n `1440`
- 4h: commodity avg `-0.0143` n `13`; crypto_alt avg `0.7222` n `240`; crypto_major avg `0.9295` n `8`; equity avg `0.4291` n `212`; fx avg `-0.0057` n `6`; index avg `0.0366` n `27`; metal avg `-0.0934` n `21`; unknown avg `7.0104` n `1202`
- 24h: commodity avg `0.8585` n `13`; crypto_alt avg `-0.1724` n `240`; crypto_major avg `0.9622` n `8`; equity avg `-1.1394` n `212`; fx avg `-0.1447` n `6`; index avg `-0.1218` n `27`; metal avg `1.281` n `21`; unknown avg `4.646` n `1121`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1497`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1308`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
