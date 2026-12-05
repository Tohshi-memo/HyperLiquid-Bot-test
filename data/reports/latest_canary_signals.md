# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T16:52:26.045007+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0323` n `13`; crypto_alt avg `1.4169` n `240`; crypto_major avg `1.2767` n `8`; equity avg `0.268` n `169`; fx avg `0.0001` n `6`; index avg `0.0303` n `27`; metal avg `0.0237` n `21`; unknown avg `1.3219` n `1271`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `1.3381` n `240`; crypto_major avg `1.2109` n `8`; equity avg `0.1451` n `169`; fx avg `0.0036` n `6`; index avg `0.0203` n `27`; metal avg `0.0218` n `21`; unknown avg `129.2494` n `1243`
- 4h: commodity avg `-0.0124` n `13`; crypto_alt avg `1.0171` n `240`; crypto_major avg `0.8359` n `8`; equity avg `0.1527` n `169`; fx avg `0.0242` n `6`; index avg `0.0125` n `27`; metal avg `0.0363` n `21`; unknown avg `5.8667` n `1235`
- 24h: commodity avg `-0.23` n `13`; crypto_alt avg `-11.6624` n `240`; crypto_major avg `-12.6834` n `8`; equity avg `-2.2913` n `169`; fx avg `-0.0318` n `6`; index avg `-0.2173` n `27`; metal avg `-0.0747` n `21`; unknown avg `187.3646` n `1069`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
