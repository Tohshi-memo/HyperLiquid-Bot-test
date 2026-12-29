# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T14:37:42.949711+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0465` n `13`; crypto_alt avg `0.0831` n `240`; crypto_major avg `0.1091` n `8`; equity avg `0.3289` n `206`; fx avg `-0.0024` n `6`; index avg `0.0219` n `27`; metal avg `-0.094` n `21`; unknown avg `2.5417` n `1406`
- 1h: commodity avg `0.1271` n `13`; crypto_alt avg `-0.2533` n `240`; crypto_major avg `0.0353` n `8`; equity avg `0.3642` n `206`; fx avg `0.0264` n `6`; index avg `0.0241` n `27`; metal avg `-0.1022` n `21`; unknown avg `0.447` n `1378`
- 4h: commodity avg `-0.1027` n `13`; crypto_alt avg `-0.3233` n `240`; crypto_major avg `-0.5001` n `8`; equity avg `0.3624` n `206`; fx avg `0.0177` n `6`; index avg `0.0144` n `27`; metal avg `-0.2408` n `21`; unknown avg `2.0481` n `1357`
- 24h: commodity avg `-0.1407` n `13`; crypto_alt avg `1.1539` n `240`; crypto_major avg `-0.107` n `8`; equity avg `1.3771` n `206`; fx avg `-0.066` n `6`; index avg `0.1136` n `27`; metal avg `0.2218` n `21`; unknown avg `254.3705` n `1096`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
