# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T16:52:33.516003+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5473` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.477` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.0888` n `240`; crypto_major avg `0.0119` n `8`; equity avg `-0.0102` n `198`; fx avg `-0.0028` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0054` n `21`; unknown avg `-0.22` n `1376`
- 1h: commodity avg `0.0248` n `13`; crypto_alt avg `0.2021` n `240`; crypto_major avg `0.1863` n `8`; equity avg `0.0629` n `198`; fx avg `0.0003` n `6`; index avg `0.0029` n `27`; metal avg `0.0167` n `21`; unknown avg `3.3696` n `1344`
- 4h: commodity avg `0.0494` n `13`; crypto_alt avg `-1.2895` n `240`; crypto_major avg `-1.5193` n `8`; equity avg `-0.3059` n `198`; fx avg `-0.0024` n `6`; index avg `-0.0423` n `27`; metal avg `0.028` n `21`; unknown avg `5.0455` n `1346`
- 24h: commodity avg `0.0546` n `13`; crypto_alt avg `-1.1003` n `240`; crypto_major avg `-0.94` n `8`; equity avg `-0.7584` n `198`; fx avg `-0.0361` n `6`; index avg `-0.1214` n `27`; metal avg `0.12` n `21`; unknown avg `6.8438` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
