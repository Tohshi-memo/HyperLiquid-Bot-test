# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T07:52:29.216934+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `0.0446` n `240`; crypto_major avg `0.1503` n `8`; equity avg `-0.0049` n `169`; fx avg `-0.0028` n `6`; index avg `-0.0024` n `27`; metal avg `0.0035` n `21`; unknown avg `164.0057` n `1271`
- 1h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.4364` n `240`; crypto_major avg `0.9064` n `8`; equity avg `0.1363` n `169`; fx avg `0.0046` n `6`; index avg `0.0129` n `27`; metal avg `0.0176` n `21`; unknown avg `5.8238` n `1255`
- 4h: commodity avg `-0.0103` n `13`; crypto_alt avg `0.1634` n `240`; crypto_major avg `0.2318` n `8`; equity avg `-0.0216` n `169`; fx avg `0.005` n `6`; index avg `-0.0123` n `27`; metal avg `0.0161` n `21`; unknown avg `11.6227` n `1221`
- 24h: commodity avg `0.0164` n `13`; crypto_alt avg `0.1789` n `240`; crypto_major avg `0.0991` n `8`; equity avg `-0.0813` n `169`; fx avg `0.0617` n `6`; index avg `-0.0853` n `27`; metal avg `0.0093` n `21`; unknown avg `263.2087` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
