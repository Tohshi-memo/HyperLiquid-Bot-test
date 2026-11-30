# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T08:57:53.914940+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0618` n `13`; crypto_alt avg `-0.0627` n `239`; crypto_major avg `-0.064` n `8`; equity avg `0.0428` n `168`; fx avg `-0.0007` n `6`; index avg `0.0004` n `27`; metal avg `-0.0202` n `21`; unknown avg `0.4933` n `1259`
- 1h: commodity avg `-0.0389` n `13`; crypto_alt avg `-0.108` n `239`; crypto_major avg `-0.2418` n `8`; equity avg `-0.0743` n `168`; fx avg `-0.0121` n `6`; index avg `-0.0134` n `27`; metal avg `-0.087` n `21`; unknown avg `0.2063` n `1195`
- 4h: commodity avg `-0.1087` n `13`; crypto_alt avg `-0.0979` n `239`; crypto_major avg `-0.6415` n `8`; equity avg `0.2997` n `168`; fx avg `-0.0322` n `6`; index avg `0.0774` n `27`; metal avg `-0.2286` n `21`; unknown avg `1.8306` n `1177`
- 24h: commodity avg `0.1176` n `13`; crypto_alt avg `1.6454` n `239`; crypto_major avg `2.2942` n `8`; equity avg `2.5328` n `168`; fx avg `-0.1224` n `6`; index avg `0.3564` n `27`; metal avg `-0.0231` n `20`; unknown avg `192.4956` n `936`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
