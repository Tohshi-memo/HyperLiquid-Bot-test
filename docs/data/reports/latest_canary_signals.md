# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T06:52:39.764829+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.721` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5914` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.1251` n `13`; crypto_alt avg `-0.0603` n `240`; crypto_major avg `-0.1556` n `8`; equity avg `-0.2315` n `188`; fx avg `-0.0145` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0837` n `21`; unknown avg `0.6551` n `1290`
- 1h: commodity avg `0.1716` n `13`; crypto_alt avg `-0.411` n `240`; crypto_major avg `-0.1652` n `8`; equity avg `-0.261` n `188`; fx avg `0.0094` n `6`; index avg `-0.0051` n `27`; metal avg `-0.1126` n `21`; unknown avg `-0.1283` n `1252`
- 4h: commodity avg `0.1416` n `13`; crypto_alt avg `-1.4702` n `240`; crypto_major avg `-1.8368` n `8`; equity avg `-1.4986` n `188`; fx avg `0.0054` n `6`; index avg `-0.1158` n `27`; metal avg `-0.2454` n `21`; unknown avg `0.1873` n `1220`
- 24h: commodity avg `0.5812` n `13`; crypto_alt avg `-3.3191` n `240`; crypto_major avg `-3.121` n `8`; equity avg `-2.5789` n `187`; fx avg `0.0482` n `6`; index avg `-0.207` n `27`; metal avg `-0.5483` n `21`; unknown avg `-0.6575` n `794`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
