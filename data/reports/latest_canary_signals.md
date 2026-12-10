# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T12:52:43.612386+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0146` n `13`; crypto_alt avg `-0.0161` n `240`; crypto_major avg `-0.1139` n `8`; equity avg `-0.0165` n `169`; fx avg `-0.0157` n `6`; index avg `-0.0207` n `27`; metal avg `0.0067` n `21`; unknown avg `-0.0163` n `1274`
- 1h: commodity avg `0.2222` n `13`; crypto_alt avg `0.1508` n `240`; crypto_major avg `0.0852` n `8`; equity avg `-0.1244` n `169`; fx avg `-0.014` n `6`; index avg `-0.0217` n `27`; metal avg `0.0325` n `21`; unknown avg `0.5588` n `1246`
- 4h: commodity avg `0.4434` n `13`; crypto_alt avg `0.0271` n `240`; crypto_major avg `0.8167` n `8`; equity avg `0.7196` n `169`; fx avg `0.0177` n `6`; index avg `0.0613` n `27`; metal avg `0.2182` n `21`; unknown avg `274.1497` n `1246`
- 24h: commodity avg `0.1327` n `13`; crypto_alt avg `0.3378` n `240`; crypto_major avg `-1.2714` n `8`; equity avg `1.4095` n `169`; fx avg `-0.053` n `6`; index avg `0.0311` n `27`; metal avg `-0.0112` n `21`; unknown avg `79.3127` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0519`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
