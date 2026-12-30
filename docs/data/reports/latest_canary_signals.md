# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T00:52:45.481198+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0185` n `13`; crypto_alt avg `0.0195` n `240`; crypto_major avg `0.0331` n `8`; equity avg `0.068` n `206`; fx avg `-0.0103` n `6`; index avg `0.0099` n `27`; metal avg `0.0494` n `21`; unknown avg `1.1458` n `1506`
- 1h: commodity avg `0.049` n `13`; crypto_alt avg `0.2098` n `240`; crypto_major avg `0.2315` n `8`; equity avg `0.1199` n `206`; fx avg `0.032` n `6`; index avg `0.0472` n `27`; metal avg `0.0497` n `21`; unknown avg `0.4614` n `1462`
- 4h: commodity avg `0.0173` n `13`; crypto_alt avg `0.6984` n `240`; crypto_major avg `0.4445` n `8`; equity avg `0.1045` n `206`; fx avg `0.0153` n `6`; index avg `0.0423` n `27`; metal avg `0.05` n `21`; unknown avg `1.0351` n `1234`
- 24h: commodity avg `-0.222` n `13`; crypto_alt avg `-0.1111` n `240`; crypto_major avg `-2.0017` n `8`; equity avg `-1.3432` n `206`; fx avg `-0.1558` n `6`; index avg `-0.0756` n `27`; metal avg `-0.3275` n `21`; unknown avg `5.2348` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
