# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T15:07:52.067418+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.03` n `13`; crypto_alt avg `-0.0434` n `240`; crypto_major avg `-0.0951` n `8`; equity avg `-0.0438` n `206`; fx avg `0.001` n `6`; index avg `-0.0061` n `27`; metal avg `0.0129` n `21`; unknown avg `2.4917` n `1480`
- 1h: commodity avg `-0.1297` n `13`; crypto_alt avg `0.1606` n `240`; crypto_major avg `0.1065` n `8`; equity avg `-0.4181` n `206`; fx avg `0.0067` n `6`; index avg `-0.0596` n `27`; metal avg `0.0049` n `21`; unknown avg `4.5493` n `1482`
- 4h: commodity avg `-0.0136` n `13`; crypto_alt avg `0.4953` n `240`; crypto_major avg `0.3753` n `8`; equity avg `-0.1128` n `206`; fx avg `0.0203` n `6`; index avg `-0.025` n `27`; metal avg `0.1947` n `21`; unknown avg `2.0777` n `1464`
- 24h: commodity avg `-1.0814` n `13`; crypto_alt avg `2.6459` n `240`; crypto_major avg `0.7139` n `8`; equity avg `-0.9245` n `206`; fx avg `-0.1724` n `6`; index avg `-0.0623` n `27`; metal avg `-0.286` n `21`; unknown avg `1.0301` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1677`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1554`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
