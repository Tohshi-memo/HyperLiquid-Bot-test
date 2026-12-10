# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T13:22:33.165867+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0412` n `13`; crypto_alt avg `0.0066` n `240`; crypto_major avg `0.1248` n `8`; equity avg `0.2441` n `169`; fx avg `0.0082` n `6`; index avg `0.0243` n `27`; metal avg `0.0578` n `21`; unknown avg `0.02` n `1270`
- 1h: commodity avg `0.103` n `13`; crypto_alt avg `0.0004` n `240`; crypto_major avg `0.406` n `8`; equity avg `0.3066` n `169`; fx avg `-0.0201` n `6`; index avg `0.025` n `27`; metal avg `0.1436` n `21`; unknown avg `-0.0066` n `1260`
- 4h: commodity avg `0.4685` n `13`; crypto_alt avg `0.2204` n `240`; crypto_major avg `1.0093` n `8`; equity avg `0.8122` n `169`; fx avg `-0.0076` n `6`; index avg `0.0742` n `27`; metal avg `0.4004` n `21`; unknown avg `0.8714` n `1242`
- 24h: commodity avg `0.1881` n `13`; crypto_alt avg `0.2856` n `240`; crypto_major avg `-1.1719` n `8`; equity avg `1.5919` n `169`; fx avg `-0.0536` n `6`; index avg `0.077` n `27`; metal avg `0.1538` n `21`; unknown avg `79.5173` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0483`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0482`, n `668`, weak_sample_signal
