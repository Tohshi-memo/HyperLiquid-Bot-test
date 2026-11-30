# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T07:07:28.447275+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0121` n `13`; crypto_alt avg `-0.0058` n `239`; crypto_major avg `0.0071` n `8`; equity avg `-0.0746` n `168`; fx avg `0.0197` n `6`; index avg `-0.0059` n `27`; metal avg `0.008` n `21`; unknown avg `40.055` n `1247`
- 1h: commodity avg `0.1074` n `13`; crypto_alt avg `0.2347` n `239`; crypto_major avg `0.2025` n `8`; equity avg `0.3772` n `168`; fx avg `0.0785` n `6`; index avg `0.0524` n `27`; metal avg `-0.0677` n `21`; unknown avg `40.1205` n `1251`
- 4h: commodity avg `0.1548` n `13`; crypto_alt avg `0.1124` n `239`; crypto_major avg `0.0852` n `8`; equity avg `1.0728` n `168`; fx avg `-0.0234` n `6`; index avg `0.1484` n `27`; metal avg `0.0007` n `21`; unknown avg `1.0617` n `1225`
- 24h: commodity avg `0.2167` n `13`; crypto_alt avg `1.4479` n `239`; crypto_major avg `2.0416` n `8`; equity avg `2.319` n `168`; fx avg `-0.0779` n `6`; index avg `0.3223` n `27`; metal avg `0.0873` n `20`; unknown avg `186.0648` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
