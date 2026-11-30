# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T07:37:26.758989+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0569` n `13`; crypto_alt avg `-0.176` n `239`; crypto_major avg `-0.3866` n `8`; equity avg `-0.1294` n `168`; fx avg `-0.0203` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0608` n `21`; unknown avg `0.2809` n `1265`
- 1h: commodity avg `-0.1314` n `13`; crypto_alt avg `-0.0773` n `239`; crypto_major avg `-0.3785` n `8`; equity avg `-0.0562` n `168`; fx avg `0.0239` n `6`; index avg `0.0161` n `27`; metal avg `-0.002` n `21`; unknown avg `40.1204` n `1257`
- 4h: commodity avg `-0.067` n `13`; crypto_alt avg `0.0115` n `239`; crypto_major avg `-0.3854` n `8`; equity avg `0.7068` n `168`; fx avg `-0.0423` n `6`; index avg `0.1291` n `27`; metal avg `-0.0692` n `21`; unknown avg `5.3859` n `1233`
- 24h: commodity avg `0.0804` n `13`; crypto_alt avg `1.1058` n `239`; crypto_major avg `1.3119` n `8`; equity avg `2.0853` n `168`; fx avg `-0.0917` n `6`; index avg `0.3244` n `27`; metal avg `0.0275` n `20`; unknown avg `185.6846` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
