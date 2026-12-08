# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T20:52:42.391176+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.6817` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0045` n `13`; crypto_alt avg `-0.0515` n `240`; crypto_major avg `-0.1714` n `8`; equity avg `-0.1096` n `169`; fx avg `0.0002` n `6`; index avg `-0.008` n `27`; metal avg `-0.0126` n `21`; unknown avg `45.4109` n `1261`
- 1h: commodity avg `0.0277` n `13`; crypto_alt avg `-0.0564` n `240`; crypto_major avg `-0.1501` n `8`; equity avg `0.1181` n `169`; fx avg `0.009` n `6`; index avg `0.019` n `27`; metal avg `-0.0178` n `21`; unknown avg `128.1148` n `1233`
- 4h: commodity avg `0.0044` n `13`; crypto_alt avg `0.6917` n `240`; crypto_major avg `1.743` n `8`; equity avg `0.8992` n `169`; fx avg `0.0049` n `6`; index avg `0.0969` n `27`; metal avg `0.0613` n `21`; unknown avg `23.5041` n `1232`
- 24h: commodity avg `0.2382` n `13`; crypto_alt avg `0.7252` n `240`; crypto_major avg `0.2162` n `8`; equity avg `4.6806` n `169`; fx avg `0.1388` n `6`; index avg `0.1712` n `27`; metal avg `-0.1989` n `21`; unknown avg `11.5274` n `1118`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
