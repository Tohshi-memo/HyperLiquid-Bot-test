# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T02:55:08.345298+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1927` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0992` n `13`; crypto_alt avg `-0.3416` n `240`; crypto_major avg `-0.3244` n `8`; equity avg `0.0182` n `212`; fx avg `-0.0039` n `6`; index avg `0.0157` n `27`; metal avg `-0.0346` n `21`; unknown avg `0.2938` n `1503`
- 1h: commodity avg `-0.1145` n `13`; crypto_alt avg `-0.5748` n `240`; crypto_major avg `-0.2594` n `8`; equity avg `-0.0307` n `212`; fx avg `-0.0031` n `6`; index avg `0.0143` n `27`; metal avg `-0.0376` n `21`; unknown avg `36.3055` n `1473`
- 4h: commodity avg `0.4366` n `13`; crypto_alt avg `-1.9691` n `240`; crypto_major avg `-1.267` n `8`; equity avg `-0.3922` n `212`; fx avg `-0.0149` n `6`; index avg `-0.0743` n `27`; metal avg `-0.1479` n `21`; unknown avg `3.2361` n `1443`
- 24h: commodity avg `1.1694` n `13`; crypto_alt avg `-3.5217` n `240`; crypto_major avg `-3.1231` n `8`; equity avg `-1.0407` n `212`; fx avg `-0.0458` n `6`; index avg `-0.1586` n `27`; metal avg `-0.2142` n `21`; unknown avg `1.6921` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1952`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1404`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
