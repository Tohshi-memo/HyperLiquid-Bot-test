# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T06:52:27.087720+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0059` n `13`; crypto_alt avg `0.2735` n `240`; crypto_major avg `-0.1338` n `8`; equity avg `0.0006` n `169`; fx avg `-0.0065` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0043` n `21`; unknown avg `-0.0193` n `1271`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `0.2958` n `240`; crypto_major avg `-0.1069` n `8`; equity avg `-0.0354` n `169`; fx avg `0.0027` n `6`; index avg `-0.0116` n `27`; metal avg `-0.0082` n `21`; unknown avg `19.2377` n `1231`
- 4h: commodity avg `0.0212` n `13`; crypto_alt avg `-0.0871` n `240`; crypto_major avg `0.0331` n `8`; equity avg `0.0223` n `169`; fx avg `0.0091` n `6`; index avg `0.0028` n `27`; metal avg `0.0135` n `21`; unknown avg `5.0606` n `1219`
- 24h: commodity avg `0.0628` n `13`; crypto_alt avg `-0.3724` n `240`; crypto_major avg `-0.8172` n `8`; equity avg `-0.2355` n `169`; fx avg `0.0436` n `6`; index avg `-0.0972` n `27`; metal avg `-0.0423` n `21`; unknown avg `252.5201` n `1041`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.132`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
