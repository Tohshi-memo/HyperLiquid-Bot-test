# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T23:07:26.490833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0148` n `13`; crypto_alt avg `0.1481` n `240`; crypto_major avg `0.2249` n `8`; equity avg `0.0885` n `170`; fx avg `-0.0105` n `6`; index avg `-0.0048` n `27`; metal avg `0.0696` n `21`; unknown avg `0.2884` n `1248`
- 1h: commodity avg `-0.0113` n `13`; crypto_alt avg `0.3102` n `240`; crypto_major avg `0.3519` n `8`; equity avg `0.2417` n `170`; fx avg `-0.0041` n `6`; index avg `0.0185` n `27`; metal avg `0.057` n `21`; unknown avg `0.0492` n `1242`
- 4h: commodity avg `0.1222` n `13`; crypto_alt avg `0.2876` n `240`; crypto_major avg `0.514` n `8`; equity avg `0.9507` n `170`; fx avg `0.0127` n `6`; index avg `0.0809` n `27`; metal avg `0.2077` n `21`; unknown avg `0.5748` n `1180`
- 24h: commodity avg `0.8801` n `13`; crypto_alt avg `-0.3617` n `240`; crypto_major avg `-1.4892` n `8`; equity avg `3.5824` n `170`; fx avg `-0.0168` n `6`; index avg `0.3717` n `27`; metal avg `-0.1989` n `21`; unknown avg `1.6304` n `1107`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1566`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0564`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0427`, n `668`, weak_sample_signal
