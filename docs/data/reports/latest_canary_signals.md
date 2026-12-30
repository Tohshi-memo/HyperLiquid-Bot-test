# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T02:07:55.049231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0668` n `13`; crypto_alt avg `-0.1494` n `240`; crypto_major avg `-0.1916` n `8`; equity avg `-0.1881` n `206`; fx avg `0.0034` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0885` n `21`; unknown avg `-0.0962` n `1478`
- 1h: commodity avg `-0.0463` n `13`; crypto_alt avg `0.0584` n `240`; crypto_major avg `0.1026` n `8`; equity avg `0.0532` n `206`; fx avg `0.0463` n `6`; index avg `0.0035` n `27`; metal avg `0.0659` n `21`; unknown avg `2.1219` n `1478`
- 4h: commodity avg `-0.1561` n `13`; crypto_alt avg `-0.0236` n `240`; crypto_major avg `-0.0497` n `8`; equity avg `0.1746` n `206`; fx avg `0.0508` n `6`; index avg `0.0499` n `27`; metal avg `-0.0717` n `21`; unknown avg `1.5595` n `1434`
- 24h: commodity avg `-0.5583` n `13`; crypto_alt avg `-0.242` n `240`; crypto_major avg `-1.8363` n `8`; equity avg `-1.1472` n `206`; fx avg `-0.0932` n `6`; index avg `-0.0543` n `27`; metal avg `-0.3947` n `21`; unknown avg `1.174` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.154`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
