# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T18:22:35.794786+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.9897` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.584` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.5636` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0751` n `13`; crypto_alt avg `-0.0283` n `240`; crypto_major avg `-0.0136` n `8`; equity avg `0.0114` n `212`; fx avg `-0.0031` n `6`; index avg `-0.0017` n `27`; metal avg `0.0734` n `21`; unknown avg `1.3254` n `1504`
- 1h: commodity avg `0.07` n `13`; crypto_alt avg `0.0382` n `240`; crypto_major avg `0.103` n `8`; equity avg `-0.1485` n `212`; fx avg `-0.017` n `6`; index avg `-0.0188` n `27`; metal avg `0.096` n `21`; unknown avg `0.0194` n `1476`
- 4h: commodity avg `0.2427` n `13`; crypto_alt avg `-2.5402` n `240`; crypto_major avg `-2.747` n `8`; equity avg `-1.2765` n `212`; fx avg `-0.0361` n `6`; index avg `-0.163` n `27`; metal avg `-0.1834` n `21`; unknown avg `12.8238` n `1456`
- 24h: commodity avg `1.0738` n `13`; crypto_alt avg `0.2696` n `240`; crypto_major avg `1.65` n `8`; equity avg `-1.4456` n `212`; fx avg `-0.1417` n `6`; index avg `-0.1754` n `27`; metal avg `1.478` n `21`; unknown avg `3.3306` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
