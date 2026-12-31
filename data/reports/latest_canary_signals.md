# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T06:52:56.022351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.3483` n `240`; crypto_major avg `-0.3635` n `8`; equity avg `-0.1284` n `206`; fx avg `-0.0112` n `6`; index avg `-0.0045` n `27`; metal avg `0.0688` n `21`; unknown avg `0.3965` n `1509`
- 1h: commodity avg `-0.0147` n `13`; crypto_alt avg `-0.1794` n `240`; crypto_major avg `-0.1681` n `8`; equity avg `-0.3761` n `206`; fx avg `-0.0047` n `6`; index avg `-0.0259` n `27`; metal avg `-0.0218` n `21`; unknown avg `1.2517` n `1463`
- 4h: commodity avg `0.0746` n `13`; crypto_alt avg `-0.0546` n `240`; crypto_major avg `0.0588` n `8`; equity avg `-0.514` n `206`; fx avg `-0.0623` n `6`; index avg `-0.0558` n `27`; metal avg `0.4079` n `21`; unknown avg `4.1199` n `1437`
- 24h: commodity avg `0.2913` n `13`; crypto_alt avg `2.9855` n `240`; crypto_major avg `3.3431` n `8`; equity avg `-1.1075` n `206`; fx avg `-0.1705` n `6`; index avg `-0.1797` n `27`; metal avg `0.8809` n `21`; unknown avg `13.5684` n `1096`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1735`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1679`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
