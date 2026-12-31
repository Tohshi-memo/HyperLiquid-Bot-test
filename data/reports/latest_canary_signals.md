# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T22:52:35.950230+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0228` n `13`; crypto_alt avg `0.0912` n `240`; crypto_major avg `0.038` n `8`; equity avg `0.004` n `212`; fx avg `0.0041` n `6`; index avg `-0.0021` n `27`; metal avg `0.0014` n `21`; unknown avg `0.3653` n `1500`
- 1h: commodity avg `0.0135` n `13`; crypto_alt avg `0.3991` n `240`; crypto_major avg `0.371` n `8`; equity avg `-0.0455` n `212`; fx avg `0.0136` n `6`; index avg `-0.002` n `27`; metal avg `-0.0047` n `21`; unknown avg `3.2676` n `1446`
- 4h: commodity avg `0.0244` n `13`; crypto_alt avg `0.8845` n `240`; crypto_major avg `1.0032` n `8`; equity avg `0.5044` n `212`; fx avg `0.0058` n `6`; index avg `0.0431` n `27`; metal avg `-0.0398` n `21`; unknown avg `2.1189` n `1202`
- 24h: commodity avg `0.8141` n `13`; crypto_alt avg `0.0207` n `240`; crypto_major avg `1.0054` n `8`; equity avg `-1.128` n `212`; fx avg `-0.1407` n `6`; index avg `-0.1249` n `27`; metal avg `1.2858` n `21`; unknown avg `2.578` n `1121`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1474`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1308`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
