# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T16:37:57.787981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0254` n `13`; crypto_alt avg `-0.1494` n `240`; crypto_major avg `0.0381` n `8`; equity avg `-0.004` n `206`; fx avg `-0.0393` n `6`; index avg `-0.001` n `27`; metal avg `-0.0114` n `21`; unknown avg `0.3` n `1410`
- 1h: commodity avg `-0.1782` n `13`; crypto_alt avg `-0.0781` n `240`; crypto_major avg `-0.0802` n `8`; equity avg `-0.4323` n `206`; fx avg `-0.0916` n `6`; index avg `-0.0226` n `27`; metal avg `-0.071` n `21`; unknown avg `8.3528` n `1364`
- 4h: commodity avg `-0.0904` n `13`; crypto_alt avg `-0.4316` n `240`; crypto_major avg `-0.2132` n `8`; equity avg `-0.3865` n `206`; fx avg `-0.092` n `6`; index avg `-0.0418` n `27`; metal avg `-0.4328` n `21`; unknown avg `1.5644` n `1366`
- 24h: commodity avg `-0.0068` n `13`; crypto_alt avg `1.471` n `240`; crypto_major avg `-0.2485` n `8`; equity avg `0.405` n `206`; fx avg `-0.1409` n `6`; index avg `0.0249` n `27`; metal avg `0.0186` n `21`; unknown avg `260.1862` n `1134`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
