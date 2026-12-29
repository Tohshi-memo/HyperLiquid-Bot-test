# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T22:22:35.722621+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `0.4608` n `240`; crypto_major avg `0.3894` n `8`; equity avg `0.061` n `206`; fx avg `-0.005` n `6`; index avg `0.0046` n `27`; metal avg `0.0061` n `21`; unknown avg `1.2244` n `1500`
- 1h: commodity avg `0.0188` n `13`; crypto_alt avg `0.6327` n `240`; crypto_major avg `0.6226` n `8`; equity avg `-0.0508` n `206`; fx avg `0.0092` n `6`; index avg `0.0023` n `27`; metal avg `0.0613` n `21`; unknown avg `0.265` n `1440`
- 4h: commodity avg `-0.117` n `13`; crypto_alt avg `1.0054` n `240`; crypto_major avg `1.0099` n `8`; equity avg `-0.2924` n `206`; fx avg `-0.0098` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0203` n `21`; unknown avg `0.6952` n `1164`
- 24h: commodity avg `-0.3517` n `13`; crypto_alt avg `1.0513` n `240`; crypto_major avg `-0.9522` n `8`; equity avg `-1.1458` n `206`; fx avg `-0.2027` n `6`; index avg `-0.0994` n `27`; metal avg `-0.1901` n `21`; unknown avg `0.6395` n `1120`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1553`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
