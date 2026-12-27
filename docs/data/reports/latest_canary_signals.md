# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T19:22:28.169151+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0117` n `13`; crypto_alt avg `0.0204` n `240`; crypto_major avg `0.0321` n `8`; equity avg `0.0487` n `206`; fx avg `-0.0008` n `6`; index avg `0.005` n `27`; metal avg `0.1065` n `21`; unknown avg `-0.2337` n `1369`
- 1h: commodity avg `0.0142` n `13`; crypto_alt avg `-0.2455` n `240`; crypto_major avg `-0.0381` n `8`; equity avg `0.0151` n `206`; fx avg `0.0062` n `6`; index avg `0.0001` n `27`; metal avg `0.1182` n `21`; unknown avg `0.0253` n `1337`
- 4h: commodity avg `0.0133` n `13`; crypto_alt avg `0.183` n `240`; crypto_major avg `0.715` n `8`; equity avg `0.0163` n `206`; fx avg `0.0178` n `6`; index avg `-0.0032` n `27`; metal avg `0.1543` n `21`; unknown avg `152.9928` n `1309`
- 24h: commodity avg `-0.0574` n `13`; crypto_alt avg `0.2621` n `240`; crypto_major avg `0.7381` n `8`; equity avg `0.5232` n `206`; fx avg `-0.0289` n `6`; index avg `0.0207` n `27`; metal avg `0.2199` n `21`; unknown avg `163.3228` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
