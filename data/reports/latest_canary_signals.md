# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T10:22:36.210485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0111` n `13`; crypto_alt avg `-0.001` n `240`; crypto_major avg `-0.0413` n `8`; equity avg `-0.0367` n `206`; fx avg `0.0174` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0402` n `21`; unknown avg `1.0034` n `1411`
- 1h: commodity avg `0.0476` n `13`; crypto_alt avg `-0.043` n `240`; crypto_major avg `-0.2147` n `8`; equity avg `-0.1914` n `206`; fx avg `-0.001` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0165` n `21`; unknown avg `0.1691` n `1385`
- 4h: commodity avg `0.1111` n `13`; crypto_alt avg `-0.0259` n `240`; crypto_major avg `-0.8021` n `8`; equity avg `-0.3709` n `206`; fx avg `0.0271` n `6`; index avg `-0.0565` n `27`; metal avg `0.1618` n `21`; unknown avg `1.4405` n `1326`
- 24h: commodity avg `-0.3196` n `13`; crypto_alt avg `1.402` n `240`; crypto_major avg `0.4402` n `8`; equity avg `1.4089` n `206`; fx avg `-0.1286` n `6`; index avg `0.1236` n `27`; metal avg `0.5549` n `21`; unknown avg `3.2769` n `1040`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
