# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T01:22:42.250521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5982` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5589` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0772` n `13`; crypto_alt avg `-0.1456` n `240`; crypto_major avg `-0.2128` n `8`; equity avg `-0.2898` n `170`; fx avg `-0.0087` n `6`; index avg `-0.0326` n `27`; metal avg `-0.1276` n `21`; unknown avg `0.5475` n `1280`
- 1h: commodity avg `0.0106` n `13`; crypto_alt avg `0.3362` n `240`; crypto_major avg `1.0568` n `8`; equity avg `0.0915` n `170`; fx avg `0.0026` n `6`; index avg `-0.017` n `27`; metal avg `-0.0359` n `21`; unknown avg `1.6798` n `1264`
- 4h: commodity avg `0.029` n `13`; crypto_alt avg `1.0001` n `240`; crypto_major avg `1.645` n `8`; equity avg `0.0861` n `170`; fx avg `-0.0374` n `6`; index avg `-0.0449` n `27`; metal avg `0.0468` n `21`; unknown avg `10.1356` n `1206`
- 24h: commodity avg `0.7772` n `13`; crypto_alt avg `0.3465` n `240`; crypto_major avg `0.199` n `8`; equity avg `4.2997` n `170`; fx avg `-0.1844` n `6`; index avg `0.412` n `27`; metal avg `-0.062` n `21`; unknown avg `3.4589` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0442`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0435`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0318`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0289`, n `668`, weak_sample_signal
