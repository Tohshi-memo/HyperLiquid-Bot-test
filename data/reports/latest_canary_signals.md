# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T05:37:33.511570+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1145` n `13`; crypto_alt avg `-0.2478` n `240`; crypto_major avg `-0.2232` n `8`; equity avg `-0.1229` n `206`; fx avg `-0.0009` n `6`; index avg `-0.0098` n `27`; metal avg `0.0144` n `21`; unknown avg `0.5774` n `1506`
- 1h: commodity avg `0.0186` n `13`; crypto_alt avg `1.2685` n `240`; crypto_major avg `1.236` n `8`; equity avg `0.4739` n `206`; fx avg `-0.0218` n `6`; index avg `0.0321` n `27`; metal avg `0.2401` n `21`; unknown avg `6.8752` n `1476`
- 4h: commodity avg `-0.1188` n `13`; crypto_alt avg `1.3984` n `240`; crypto_major avg `0.7473` n `8`; equity avg `0.1606` n `206`; fx avg `-0.0476` n `6`; index avg `0.0238` n `27`; metal avg `0.1566` n `21`; unknown avg `378.8759` n `1452`
- 24h: commodity avg `-0.697` n `13`; crypto_alt avg `0.5651` n `240`; crypto_major avg `-1.5837` n `8`; equity avg `-1.2017` n `206`; fx avg `-0.0883` n `6`; index avg `-0.0578` n `27`; metal avg `-0.3463` n `21`; unknown avg `5.512` n `1082`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1599`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1466`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
