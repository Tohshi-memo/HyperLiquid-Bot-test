# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T15:07:38.308544+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0314` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0439` n `13`; crypto_alt avg `0.045` n `240`; crypto_major avg `0.1791` n `8`; equity avg `-0.0428` n `188`; fx avg `0.0071` n `6`; index avg `0.0021` n `27`; metal avg `0.0086` n `21`; unknown avg `1.077` n `1356`
- 1h: commodity avg `-0.1567` n `13`; crypto_alt avg `-0.2775` n `240`; crypto_major avg `-0.5692` n `8`; equity avg `0.5551` n `188`; fx avg `-0.0088` n `6`; index avg `0.0606` n `27`; metal avg `0.0208` n `21`; unknown avg `1.2125` n `1354`
- 4h: commodity avg `-0.1833` n `13`; crypto_alt avg `-0.4195` n `240`; crypto_major avg `-1.0335` n `8`; equity avg `0.0121` n `188`; fx avg `-0.0283` n `6`; index avg `-0.0021` n `27`; metal avg `-0.1849` n `21`; unknown avg `73.3052` n `1344`
- 24h: commodity avg `-0.8743` n `13`; crypto_alt avg `1.4917` n `240`; crypto_major avg `1.4479` n `8`; equity avg `0.6366` n `188`; fx avg `-0.0927` n `6`; index avg `0.1355` n `27`; metal avg `-0.0874` n `21`; unknown avg `2.48` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.197`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
