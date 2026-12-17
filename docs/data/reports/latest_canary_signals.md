# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T01:52:27.752914+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1731` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1486` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.8503` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.038` n `13`; crypto_alt avg `0.3169` n `240`; crypto_major avg `0.0978` n `8`; equity avg `0.1317` n `170`; fx avg `-0.0195` n `6`; index avg `0.0141` n `27`; metal avg `-0.026` n `21`; unknown avg `0.5057` n `1282`
- 1h: commodity avg `0.1204` n `13`; crypto_alt avg `0.9219` n `240`; crypto_major avg `1.1343` n `8`; equity avg `0.3579` n `170`; fx avg `-0.0071` n `6`; index avg `0.0287` n `27`; metal avg `0.1144` n `21`; unknown avg `1.5205` n `1264`
- 4h: commodity avg `0.1408` n `13`; crypto_alt avg `1.5355` n `240`; crypto_major avg `2.3139` n `8`; equity avg `0.4636` n `170`; fx avg `-0.037` n `6`; index avg `0.0003` n `27`; metal avg `0.1653` n `21`; unknown avg `2.7805` n `1216`
- 24h: commodity avg `0.8189` n `13`; crypto_alt avg `0.9771` n `240`; crypto_major avg `1.1974` n `8`; equity avg `4.9395` n `170`; fx avg `-0.2023` n `6`; index avg `0.4667` n `27`; metal avg `0.1103` n `21`; unknown avg `2.9412` n `1103`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0467`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0427`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0379`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0316`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.03`, n `668`, weak_sample_signal
