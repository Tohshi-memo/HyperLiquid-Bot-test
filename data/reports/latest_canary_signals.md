# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T22:22:56.502401+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0317` n `13`; crypto_alt avg `0.2314` n `240`; crypto_major avg `0.3396` n `8`; equity avg `0.0186` n `212`; fx avg `0.0036` n `6`; index avg `0.0088` n `27`; metal avg `0.0075` n `21`; unknown avg `0.931` n `1504`
- 1h: commodity avg `-0.0166` n `13`; crypto_alt avg `0.3577` n `240`; crypto_major avg `0.3936` n `8`; equity avg `-0.0436` n `212`; fx avg `0.0105` n `6`; index avg `-0.0018` n `27`; metal avg `0.0237` n `21`; unknown avg `3.2414` n `1434`
- 4h: commodity avg `0.0045` n `13`; crypto_alt avg `0.7599` n `240`; crypto_major avg `1.0314` n `8`; equity avg `0.5857` n `212`; fx avg `0.0055` n `6`; index avg `0.0495` n `27`; metal avg `-0.1103` n `21`; unknown avg `3.0968` n `1206`
- 24h: commodity avg `0.8487` n `13`; crypto_alt avg `-0.3851` n `240`; crypto_major avg `0.8494` n `8`; equity avg `-1.1472` n `212`; fx avg `-0.1431` n `6`; index avg `-0.1268` n `27`; metal avg `1.2717` n `21`; unknown avg `2.2038` n `1125`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1465`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
