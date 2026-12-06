# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T05:07:28.555497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0138` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.9247` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0086` n `13`; crypto_alt avg `0.0348` n `240`; crypto_major avg `-0.4279` n `8`; equity avg `-0.084` n `169`; fx avg `0.0003` n `6`; index avg `-0.0123` n `27`; metal avg `-0.0083` n `21`; unknown avg `0.1609` n `1251`
- 1h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.3817` n `240`; crypto_major avg `-0.4448` n `8`; equity avg `-0.1754` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0127` n `27`; metal avg `-0.0046` n `21`; unknown avg `25.1178` n `1245`
- 4h: commodity avg `0.0596` n `13`; crypto_alt avg `0.2522` n `240`; crypto_major avg `2.0212` n `8`; equity avg `0.0965` n `169`; fx avg `0.0194` n `6`; index avg `0.036` n `27`; metal avg `0.0074` n `21`; unknown avg `5.6027` n `1237`
- 24h: commodity avg `0.1024` n `13`; crypto_alt avg `-0.8327` n `240`; crypto_major avg `-0.5067` n `8`; equity avg `-0.1467` n `169`; fx avg `0.0594` n `6`; index avg `-0.08` n `27`; metal avg `-0.0312` n `21`; unknown avg `252.6881` n `1040`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
