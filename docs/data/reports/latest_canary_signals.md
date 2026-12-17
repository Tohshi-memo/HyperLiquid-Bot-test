# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T01:37:32.253636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0846` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0112` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.8509` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0669` n `13`; crypto_alt avg `0.3268` n `240`; crypto_major avg `0.7103` n `8`; equity avg `0.3884` n `170`; fx avg `0.028` n `6`; index avg `0.0496` n `27`; metal avg `0.1616` n `21`; unknown avg `0.5547` n `1280`
- 1h: commodity avg `0.0774` n `13`; crypto_alt avg `0.3608` n `240`; crypto_major avg `1.0871` n `8`; equity avg `0.2787` n `170`; fx avg `0.0271` n `6`; index avg `0.0173` n `27`; metal avg `0.0766` n `21`; unknown avg `1.5536` n `1264`
- 4h: commodity avg `0.1182` n `13`; crypto_alt avg `1.2291` n `240`; crypto_major avg `2.2028` n `8`; equity avg `0.3519` n `170`; fx avg `-0.0186` n `6`; index avg `-0.0104` n `27`; metal avg `0.1916` n `21`; unknown avg `9.5233` n `1216`
- 24h: commodity avg `0.7529` n `13`; crypto_alt avg `0.7255` n `240`; crypto_major avg `1.0912` n `8`; equity avg `4.9164` n `170`; fx avg `-0.1471` n `6`; index avg `0.4682` n `27`; metal avg `0.1464` n `21`; unknown avg `3.2159` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0433`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0429`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0428`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0316`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0304`, n `668`, weak_sample_signal
