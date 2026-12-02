# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T07:37:33.469497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0303` n `13`; crypto_alt avg `0.0669` n `240`; crypto_major avg `0.1155` n `8`; equity avg `0.0981` n `168`; fx avg `0.0155` n `6`; index avg `0.0101` n `27`; metal avg `0.0207` n `21`; unknown avg `0.1702` n `1263`
- 1h: commodity avg `-0.0157` n `13`; crypto_alt avg `0.1923` n `240`; crypto_major avg `0.0951` n `8`; equity avg `-0.1606` n `168`; fx avg `0.0065` n `6`; index avg `0.0138` n `27`; metal avg `-0.0632` n `21`; unknown avg `7.6513` n `1257`
- 4h: commodity avg `0.1208` n `13`; crypto_alt avg `0.6095` n `240`; crypto_major avg `0.5849` n `8`; equity avg `-0.1167` n `168`; fx avg `0.025` n `6`; index avg `-0.0268` n `27`; metal avg `0.3258` n `21`; unknown avg `14.5947` n `1226`
- 24h: commodity avg `1.0319` n `13`; crypto_alt avg `-0.9827` n `240`; crypto_major avg `-1.0404` n `8`; equity avg `0.5993` n `168`; fx avg `0.0177` n `6`; index avg `0.0738` n `27`; metal avg `-0.108` n `21`; unknown avg `9.3652` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0455`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0412`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0399`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.039`, n `668`, weak_sample_signal
