# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T08:22:43.680906+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.012` n `13`; crypto_alt avg `0.1329` n `240`; crypto_major avg `0.3416` n `8`; equity avg `0.1829` n `170`; fx avg `-0.0056` n `6`; index avg `0.0305` n `27`; metal avg `-0.0133` n `21`; unknown avg `0.1848` n `1258`
- 1h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.0218` n `240`; crypto_major avg `0.0491` n `8`; equity avg `0.1122` n `170`; fx avg `0.0169` n `6`; index avg `0.0395` n `27`; metal avg `-0.1169` n `21`; unknown avg `0.2443` n `1172`
- 4h: commodity avg `-0.1353` n `13`; crypto_alt avg `0.4224` n `240`; crypto_major avg `0.6531` n `8`; equity avg `0.5591` n `170`; fx avg `-0.0382` n `6`; index avg `0.0768` n `27`; metal avg `0.0361` n `21`; unknown avg `-0.0605` n `1154`
- 24h: commodity avg `0.9313` n `13`; crypto_alt avg `1.9242` n `240`; crypto_major avg `1.4642` n `8`; equity avg `3.5682` n `170`; fx avg `-0.1521` n `6`; index avg `0.3216` n `27`; metal avg `0.3583` n `21`; unknown avg `1.6937` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0553`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0449`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0399`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0278`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0256`, n `668`, weak_sample_signal
