# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T19:37:24.002556+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.757` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `-0.096` n `240`; crypto_major avg `-0.0084` n `8`; equity avg `-0.146` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0265` n `27`; metal avg `0.0002` n `21`; unknown avg `5.5205` n `1271`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `0.0933` n `240`; crypto_major avg `-0.1488` n `8`; equity avg `-0.2959` n `169`; fx avg `-0.0008` n `6`; index avg `-0.0433` n `27`; metal avg `0.0148` n `21`; unknown avg `5.6612` n `1255`
- 4h: commodity avg `0.0002` n `13`; crypto_alt avg `2.0734` n `240`; crypto_major avg `1.7678` n `8`; equity avg `0.3741` n `169`; fx avg `0.0012` n `6`; index avg `0.0303` n `27`; metal avg `0.0108` n `21`; unknown avg `63.6099` n `1195`
- 24h: commodity avg `-0.1725` n `13`; crypto_alt avg `-9.8266` n `240`; crypto_major avg `-10.5592` n `8`; equity avg `-1.9884` n `169`; fx avg `-0.0152` n `6`; index avg `-0.1818` n `27`; metal avg `-0.1401` n `21`; unknown avg `242.4598` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
