# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T05:07:35.827812+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.03` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.9247` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0303` n `13`; crypto_alt avg `0.5157` n `240`; crypto_major avg `0.7127` n `8`; equity avg `0.0843` n `169`; fx avg `0.0035` n `6`; index avg `0.0065` n `27`; metal avg `-0.003` n `21`; unknown avg `0.3313` n `1250`
- 1h: commodity avg `0.0102` n `13`; crypto_alt avg `1.1906` n `240`; crypto_major avg `1.4516` n `8`; equity avg `0.0706` n `169`; fx avg `-0.0241` n `6`; index avg `-0.006` n `27`; metal avg `-0.0242` n `21`; unknown avg `0.1317` n `1246`
- 4h: commodity avg `0.0099` n `13`; crypto_alt avg `3.2334` n `240`; crypto_major avg `1.9681` n `8`; equity avg `1.1787` n `169`; fx avg `-0.0014` n `6`; index avg `0.1123` n `27`; metal avg `0.0434` n `21`; unknown avg `3.2647` n `1240`
- 24h: commodity avg `-0.7155` n `13`; crypto_alt avg `-10.3278` n `240`; crypto_major avg `-10.3006` n `8`; equity avg `-1.5296` n `169`; fx avg `0.0345` n `6`; index avg `-0.1777` n `27`; metal avg `0.8452` n `21`; unknown avg `-1.0163` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
