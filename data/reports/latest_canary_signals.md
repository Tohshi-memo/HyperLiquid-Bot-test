# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T15:22:32.406200+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `-0.4307` n `240`; crypto_major avg `-0.3508` n `8`; equity avg `-0.3025` n `206`; fx avg `-0.0036` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0259` n `21`; unknown avg `2.5415` n `1508`
- 1h: commodity avg `-0.2347` n `13`; crypto_alt avg `-0.5163` n `240`; crypto_major avg `-0.6382` n `8`; equity avg `-0.6874` n `206`; fx avg `0.0145` n `6`; index avg `-0.0655` n `27`; metal avg `0.0315` n `21`; unknown avg `4.9488` n `1480`
- 4h: commodity avg `-0.0401` n `13`; crypto_alt avg `-0.1782` n `240`; crypto_major avg `-0.3995` n `8`; equity avg `-0.4779` n `206`; fx avg `0.037` n `6`; index avg `-0.0399` n `27`; metal avg `0.151` n `21`; unknown avg `2.5695` n `1462`
- 24h: commodity avg `-1.0094` n `13`; crypto_alt avg `2.2022` n `240`; crypto_major avg `0.7385` n `8`; equity avg `-0.9717` n `206`; fx avg `-0.186` n `6`; index avg `-0.0447` n `27`; metal avg `-0.216` n `21`; unknown avg `1.5389` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1683`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1556`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
