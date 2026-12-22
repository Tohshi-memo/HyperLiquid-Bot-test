# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T06:07:33.655522+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.7069` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5891` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0342` n `13`; crypto_alt avg `-0.1303` n `240`; crypto_major avg `-0.0017` n `8`; equity avg `-0.0686` n `188`; fx avg `0.0019` n `6`; index avg `-0.0015` n `27`; metal avg `0.0528` n `21`; unknown avg `0.0722` n `1258`
- 1h: commodity avg `0.0674` n `13`; crypto_alt avg `-0.9924` n `240`; crypto_major avg `-1.6189` n `8`; equity avg `-0.5016` n `188`; fx avg `-0.0077` n `6`; index avg `-0.0298` n `27`; metal avg `0.088` n `21`; unknown avg `1.2987` n `1258`
- 4h: commodity avg `0.0649` n `13`; crypto_alt avg `-0.726` n `240`; crypto_major avg `-1.0683` n `8`; equity avg `-1.4978` n `188`; fx avg `-0.0124` n `6`; index avg `-0.1269` n `27`; metal avg `-0.1763` n `21`; unknown avg `0.6917` n `1230`
- 24h: commodity avg `0.3089` n `13`; crypto_alt avg `-3.196` n `240`; crypto_major avg `-2.8156` n `8`; equity avg `-2.369` n `187`; fx avg `0.0332` n `6`; index avg `-0.2071` n `27`; metal avg `-0.4131` n `21`; unknown avg `2.0825` n `800`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0585`, n `668`, weak_sample_signal
