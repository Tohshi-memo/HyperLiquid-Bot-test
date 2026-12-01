# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T01:52:29.823439+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0148` n `13`; crypto_alt avg `0.1294` n `239`; crypto_major avg `-0.0443` n `8`; equity avg `0.0393` n `168`; fx avg `0.013` n `6`; index avg `0.0046` n `27`; metal avg `-0.0712` n `21`; unknown avg `2.0864` n `1267`
- 1h: commodity avg `-0.0393` n `13`; crypto_alt avg `0.0891` n `239`; crypto_major avg `-0.177` n `8`; equity avg `-0.0574` n `168`; fx avg `0.0257` n `6`; index avg `0.0439` n `27`; metal avg `-0.1085` n `21`; unknown avg `1.1361` n `1259`
- 4h: commodity avg `-0.0719` n `13`; crypto_alt avg `0.9968` n `239`; crypto_major avg `0.9146` n `8`; equity avg `0.2043` n `168`; fx avg `0.0269` n `6`; index avg `0.072` n `27`; metal avg `-0.1867` n `21`; unknown avg `2.3352` n `1219`
- 24h: commodity avg `-0.4061` n `13`; crypto_alt avg `1.3541` n `239`; crypto_major avg `0.8096` n `8`; equity avg `2.2997` n `168`; fx avg `-0.2553` n `6`; index avg `0.2555` n `27`; metal avg `-0.711` n `21`; unknown avg `116.699` n `1059`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0404`, n `668`, weak_sample_signal
