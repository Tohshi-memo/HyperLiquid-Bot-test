# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T12:52:33.895560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1188` n `13`; crypto_alt avg `0.0847` n `240`; crypto_major avg `0.0325` n `8`; equity avg `0.1067` n `206`; fx avg `0.0003` n `6`; index avg `0.015` n `27`; metal avg `-0.035` n `21`; unknown avg `0.9222` n `1506`
- 1h: commodity avg `0.1786` n `13`; crypto_alt avg `-0.019` n `240`; crypto_major avg `-0.0993` n `8`; equity avg `0.2057` n `206`; fx avg `0.009` n `6`; index avg `0.0412` n `27`; metal avg `-0.0927` n `21`; unknown avg `1.7004` n `1464`
- 4h: commodity avg `-0.0785` n `13`; crypto_alt avg `0.3419` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `0.4351` n `206`; fx avg `0.0298` n `6`; index avg `0.0642` n `27`; metal avg `-0.3473` n `21`; unknown avg `2.2832` n `1464`
- 24h: commodity avg `-0.7447` n `13`; crypto_alt avg `1.7866` n `240`; crypto_major avg `0.2785` n `8`; equity avg `-0.4496` n `206`; fx avg `-0.1881` n `6`; index avg `0.0009` n `27`; metal avg `-0.8312` n `21`; unknown avg `1.0805` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.169`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
