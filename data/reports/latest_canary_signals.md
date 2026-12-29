# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T01:52:54.882667+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.57` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0201` n `13`; crypto_alt avg `0.0815` n `240`; crypto_major avg `0.0684` n `8`; equity avg `0.1377` n `206`; fx avg `-0.0082` n `6`; index avg `0.0102` n `27`; metal avg `-0.1073` n `21`; unknown avg `0.3213` n `1400`
- 1h: commodity avg `0.2022` n `13`; crypto_alt avg `0.2272` n `240`; crypto_major avg `0.0643` n `8`; equity avg `0.1274` n `206`; fx avg `-0.0175` n `6`; index avg `-0.0011` n `27`; metal avg `0.0288` n `21`; unknown avg `0.7683` n `1378`
- 4h: commodity avg `0.1304` n `13`; crypto_alt avg `1.1842` n `240`; crypto_major avg `0.8873` n `8`; equity avg `0.3342` n `206`; fx avg `-0.0558` n `6`; index avg `0.0076` n `27`; metal avg `0.1625` n `21`; unknown avg `0.0218` n `1332`
- 24h: commodity avg `-0.3192` n `13`; crypto_alt avg `0.0747` n `240`; crypto_major avg `0.1376` n `8`; equity avg `0.6392` n `206`; fx avg `-0.0226` n `6`; index avg `0.1206` n `27`; metal avg `0.0571` n `21`; unknown avg `5.9042` n `933`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
