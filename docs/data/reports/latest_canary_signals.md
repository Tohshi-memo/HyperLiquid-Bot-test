# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T18:52:33.996762+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.74` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0286` n `13`; crypto_alt avg `-0.0185` n `240`; crypto_major avg `-0.14` n `8`; equity avg `-0.0061` n `206`; fx avg `0.0022` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.068` n `1378`
- 1h: commodity avg `0.0607` n `13`; crypto_alt avg `0.1829` n `240`; crypto_major avg `-0.0664` n `8`; equity avg `0.424` n `206`; fx avg `0.0021` n `6`; index avg `0.0384` n `27`; metal avg `0.0383` n `21`; unknown avg `0.9758` n `1346`
- 4h: commodity avg `-0.1413` n `13`; crypto_alt avg `-0.3784` n `240`; crypto_major avg `-0.1137` n `8`; equity avg `0.3902` n `206`; fx avg `-0.0285` n `6`; index avg `0.062` n `27`; metal avg `0.001` n `21`; unknown avg `124.8257` n `1300`
- 24h: commodity avg `-0.8857` n `13`; crypto_alt avg `-3.8141` n `240`; crypto_major avg `-3.3621` n `8`; equity avg `-1.4071` n `206`; fx avg `0.0603` n `6`; index avg `-0.0635` n `27`; metal avg `-0.5254` n `21`; unknown avg `178.948` n `991`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
