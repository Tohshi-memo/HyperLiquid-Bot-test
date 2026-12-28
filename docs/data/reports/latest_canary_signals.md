# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T18:37:34.856960+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.81` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `0.0351` n `240`; crypto_major avg `0.0689` n `8`; equity avg `0.295` n `206`; fx avg `-0.0025` n `6`; index avg `0.0246` n `27`; metal avg `0.0042` n `21`; unknown avg `0.8629` n `1376`
- 1h: commodity avg `0.0548` n `13`; crypto_alt avg `0.2111` n `240`; crypto_major avg `0.0199` n `8`; equity avg `0.2595` n `206`; fx avg `-0.005` n `6`; index avg `0.0285` n `27`; metal avg `0.0274` n `21`; unknown avg `0.8667` n `1346`
- 4h: commodity avg `-0.2213` n `13`; crypto_alt avg `-0.2142` n `240`; crypto_major avg `0.2401` n `8`; equity avg `0.4564` n `206`; fx avg `-0.0347` n `6`; index avg `0.0577` n `27`; metal avg `-0.0032` n `21`; unknown avg `124.3384` n `1300`
- 24h: commodity avg `-0.8892` n `13`; crypto_alt avg `-3.7282` n `240`; crypto_major avg `-3.0859` n `8`; equity avg `-1.3684` n `206`; fx avg `0.0594` n `6`; index avg `-0.0643` n `27`; metal avg `-0.5118` n `21`; unknown avg `493.486` n `993`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1476`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
