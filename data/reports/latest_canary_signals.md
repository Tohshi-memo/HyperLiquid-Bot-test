# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T13:52:28.522262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-4.2472` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `4.2417` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-4.2096` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.4517` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.6` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0112` n `13`; crypto_alt avg `0.7223` n `240`; crypto_major avg `0.6611` n `8`; equity avg `0.2278` n `169`; fx avg `-0.0008` n `6`; index avg `0.0208` n `27`; metal avg `0.0037` n `21`; unknown avg `157.6853` n `1271`
- 1h: commodity avg `-0.0145` n `13`; crypto_alt avg `0.568` n `240`; crypto_major avg `0.2812` n `8`; equity avg `-0.0128` n `169`; fx avg `-0.0054` n `6`; index avg `-0.0006` n `27`; metal avg `-0.016` n `21`; unknown avg `4.8219` n `1255`
- 4h: commodity avg `-0.0478` n `13`; crypto_alt avg `-3.3484` n `240`; crypto_major avg `-4.295` n `8`; equity avg `-0.8433` n `169`; fx avg `-0.0127` n `6`; index avg `-0.0533` n `27`; metal avg `-0.0854` n `21`; unknown avg `178.107` n `1207`
- 24h: commodity avg `-0.2359` n `13`; crypto_alt avg `-13.9113` n `240`; crypto_major avg `-15.32` n `8`; equity avg `-3.2305` n `169`; fx avg `-0.0246` n `6`; index avg `-0.2815` n `27`; metal avg `0.2698` n `21`; unknown avg `187.1271` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
