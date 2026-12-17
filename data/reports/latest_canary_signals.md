# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T04:07:54.032417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.841` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `0.0222` n `240`; crypto_major avg `-0.0035` n `8`; equity avg `0.0654` n `170`; fx avg `-0.0079` n `6`; index avg `0.0181` n `27`; metal avg `0.0402` n `21`; unknown avg `-0.1101` n `1248`
- 1h: commodity avg `0.0251` n `13`; crypto_alt avg `0.2696` n `240`; crypto_major avg `0.1693` n `8`; equity avg `-0.013` n `170`; fx avg `0.0013` n `6`; index avg `-0.0368` n `27`; metal avg `0.0746` n `21`; unknown avg `-0.2902` n `1244`
- 4h: commodity avg `0.3409` n `13`; crypto_alt avg `1.8081` n `240`; crypto_major avg `2.1423` n `8`; equity avg `0.9444` n `170`; fx avg `0.0073` n `6`; index avg `0.0483` n `27`; metal avg `0.3013` n `21`; unknown avg `3.1895` n `1242`
- 24h: commodity avg `1.0431` n `13`; crypto_alt avg `0.6639` n `240`; crypto_major avg `0.3442` n `8`; equity avg `3.063` n `170`; fx avg `-0.1371` n `6`; index avg `0.2061` n `27`; metal avg `0.1183` n `21`; unknown avg `1.5485` n `1091`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0403`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0322`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0307`, n `668`, weak_sample_signal
