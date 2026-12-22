# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T05:37:44.743009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.6026` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5398` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0205` n `13`; crypto_alt avg `-0.4492` n `240`; crypto_major avg `-0.8411` n `8`; equity avg `-0.1574` n `188`; fx avg `0.0149` n `6`; index avg `-0.0178` n `27`; metal avg `-0.0452` n `21`; unknown avg `-0.2215` n `1294`
- 1h: commodity avg `-0.0152` n `13`; crypto_alt avg `-1.0363` n `240`; crypto_major avg `-1.5746` n `8`; equity avg `-0.2591` n `188`; fx avg `-0.0007` n `6`; index avg `-0.0348` n `27`; metal avg `0.028` n `21`; unknown avg `7.5105` n `1274`
- 4h: commodity avg `0.0244` n `13`; crypto_alt avg `-0.2952` n `240`; crypto_major avg `-0.5094` n `8`; equity avg `-1.3096` n `188`; fx avg `0.034` n `6`; index avg `-0.1198` n `27`; metal avg `-0.1662` n `21`; unknown avg `0.6026` n `1246`
- 24h: commodity avg `0.1872` n `13`; crypto_alt avg `-2.8287` n `240`; crypto_major avg `-2.3362` n `8`; equity avg `-2.0403` n `187`; fx avg `0.0519` n `6`; index avg `-0.1863` n `27`; metal avg `-0.4463` n `21`; unknown avg `0.5581` n `798`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
