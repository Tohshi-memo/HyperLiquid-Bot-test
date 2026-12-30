# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T12:22:37.117200+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.101` n `13`; crypto_alt avg `0.0224` n `240`; crypto_major avg `-0.1086` n `8`; equity avg `0.0358` n `206`; fx avg `-0.0115` n `6`; index avg `0.0022` n `27`; metal avg `-0.011` n `21`; unknown avg `0.5482` n `1506`
- 1h: commodity avg `0.1473` n `13`; crypto_alt avg `-0.0513` n `240`; crypto_major avg `-0.3666` n `8`; equity avg `0.1382` n `206`; fx avg `0.0061` n `6`; index avg `0.0291` n `27`; metal avg `-0.0842` n `21`; unknown avg `0.5` n `1464`
- 4h: commodity avg `0.0066` n `13`; crypto_alt avg `0.5223` n `240`; crypto_major avg `0.0983` n `8`; equity avg `0.3797` n `206`; fx avg `-0.0122` n `6`; index avg `0.0517` n `27`; metal avg `-0.2869` n `21`; unknown avg `1.3155` n `1464`
- 24h: commodity avg `-0.7188` n `13`; crypto_alt avg `2.0736` n `240`; crypto_major avg `0.2887` n `8`; equity avg `-0.4235` n `206`; fx avg `-0.2229` n `6`; index avg `0.0003` n `27`; metal avg `-0.7899` n `21`; unknown avg `1.4689` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1583`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
