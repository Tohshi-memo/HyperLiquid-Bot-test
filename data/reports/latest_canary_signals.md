# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T04:07:41.843720+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8712` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8117` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `0.0178` n `240`; crypto_major avg `0.0266` n `8`; equity avg `0.045` n `188`; fx avg `-0.0133` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0065` n `21`; unknown avg `0.3087` n `1342`
- 1h: commodity avg `-0.0845` n `13`; crypto_alt avg `-0.1644` n `240`; crypto_major avg `-0.407` n `8`; equity avg `-0.007` n `188`; fx avg `-0.0303` n `6`; index avg `0.0108` n `27`; metal avg `-0.1331` n `21`; unknown avg `233.3248` n `1340`
- 4h: commodity avg `-0.1582` n `13`; crypto_alt avg `-1.5328` n `240`; crypto_major avg `-1.995` n `8`; equity avg `-1.1203` n `188`; fx avg `-0.0486` n `6`; index avg `-0.1238` n `27`; metal avg `-0.1833` n `21`; unknown avg `0.3827` n `1340`
- 24h: commodity avg `0.5769` n `13`; crypto_alt avg `0.2886` n `240`; crypto_major avg `1.2747` n `8`; equity avg `-2.0689` n `188`; fx avg `-0.0232` n `6`; index avg `-0.1323` n `27`; metal avg `-0.1609` n `21`; unknown avg `2.7921` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
