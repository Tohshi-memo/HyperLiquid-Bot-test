# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T14:37:27.388211+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.7002` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.6893` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.2176` n `240`; crypto_major avg `-0.3707` n `8`; equity avg `-0.135` n `170`; fx avg `0.0072` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0131` n `21`; unknown avg `0.4385` n `1289`
- 1h: commodity avg `-0.0057` n `13`; crypto_alt avg `-0.8261` n `240`; crypto_major avg `-1.7169` n `8`; equity avg `-0.3404` n `170`; fx avg `0.0029` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0276` n `21`; unknown avg `3.8566` n `1267`
- 4h: commodity avg `0.0392` n `13`; crypto_alt avg `0.0188` n `240`; crypto_major avg `-0.2487` n `8`; equity avg `-0.1228` n `170`; fx avg `0.0152` n `6`; index avg `-0.0105` n `27`; metal avg `0.0048` n `21`; unknown avg `2.2547` n `1261`
- 24h: commodity avg `0.0494` n `13`; crypto_alt avg `-0.9498` n `240`; crypto_major avg `-1.0237` n `8`; equity avg `-0.6348` n `170`; fx avg `0.0028` n `6`; index avg `-0.041` n `27`; metal avg `-0.0233` n `21`; unknown avg `1.435` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
