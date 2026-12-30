# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T16:22:34.201677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0366` n `13`; crypto_alt avg `-0.1689` n `240`; crypto_major avg `-0.1659` n `8`; equity avg `-0.1744` n `206`; fx avg `-0.0056` n `6`; index avg `-0.0157` n `27`; metal avg `-0.0622` n `21`; unknown avg `-0.1139` n `1509`
- 1h: commodity avg `-0.0559` n `13`; crypto_alt avg `-0.3996` n `240`; crypto_major avg `-0.4548` n `8`; equity avg `-0.5952` n `206`; fx avg `0.0007` n `6`; index avg `-0.0822` n `27`; metal avg `-0.2206` n `21`; unknown avg `9.4339` n `1464`
- 4h: commodity avg `-0.2406` n `13`; crypto_alt avg `-0.5245` n `240`; crypto_major avg `-0.487` n `8`; equity avg `-1.1973` n `206`; fx avg `0.0315` n `6`; index avg `-0.1506` n `27`; metal avg `0.014` n `21`; unknown avg `4.4941` n `1462`
- 24h: commodity avg `-0.8888` n `13`; crypto_alt avg `1.5235` n `240`; crypto_major avg `-0.0457` n `8`; equity avg `-1.3321` n `206`; fx avg `-0.1311` n `6`; index avg `-0.1214` n `27`; metal avg `-0.3614` n `21`; unknown avg `0.6453` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1714`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1583`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
