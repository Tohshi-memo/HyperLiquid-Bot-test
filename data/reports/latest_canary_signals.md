# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T05:52:28.626035+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0033` n `13`; crypto_alt avg `-0.1816` n `240`; crypto_major avg `-0.1482` n `8`; equity avg `-0.0307` n `169`; fx avg `-0.0005` n `6`; index avg `0.0002` n `27`; metal avg `-0.0029` n `21`; unknown avg `18.5222` n `1271`
- 1h: commodity avg `-0.0136` n `13`; crypto_alt avg `-0.1636` n `240`; crypto_major avg `-0.6795` n `8`; equity avg `-0.0643` n `169`; fx avg `0.0003` n `6`; index avg `-0.0139` n `27`; metal avg `-0.0021` n `21`; unknown avg `23.4824` n `1255`
- 4h: commodity avg `0.0275` n `13`; crypto_alt avg `-0.2355` n `240`; crypto_major avg `0.9938` n `8`; equity avg `0.1354` n `169`; fx avg `0.0126` n `6`; index avg `0.0272` n `27`; metal avg `0.0161` n `21`; unknown avg `5.0736` n `1237`
- 24h: commodity avg `0.1062` n `13`; crypto_alt avg `-0.3276` n `240`; crypto_major avg `-0.0763` n `8`; equity avg `-0.0416` n `169`; fx avg `0.0733` n `6`; index avg `-0.0739` n `27`; metal avg `-0.0234` n `21`; unknown avg `252.8254` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
