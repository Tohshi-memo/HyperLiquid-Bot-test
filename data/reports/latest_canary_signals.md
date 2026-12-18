# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T00:22:27.322657+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7234` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6857` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.384` n `240`; crypto_major avg `0.3027` n `8`; equity avg `0.1931` n `170`; fx avg `-0.0116` n `6`; index avg `0.0384` n `27`; metal avg `-0.0453` n `21`; unknown avg `1.0118` n `1281`
- 1h: commodity avg `-0.0305` n `13`; crypto_alt avg `0.0648` n `240`; crypto_major avg `-0.0825` n `8`; equity avg `-0.0779` n `170`; fx avg `-0.0558` n `6`; index avg `-0.0724` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.0218` n `1247`
- 4h: commodity avg `-0.0379` n `13`; crypto_alt avg `-0.8516` n `240`; crypto_major avg `-1.8914` n `8`; equity avg `-1.7498` n `170`; fx avg `-0.0628` n `6`; index avg `-0.2057` n `27`; metal avg `-0.168` n `21`; unknown avg `4.6968` n `1197`
- 24h: commodity avg `0.213` n `13`; crypto_alt avg `4.534` n `240`; crypto_major avg `3.489` n `8`; equity avg `3.3446` n `170`; fx avg `-0.1379` n `6`; index avg `0.3259` n `27`; metal avg `0.527` n `21`; unknown avg `289.9809` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1641`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1573`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1482`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
