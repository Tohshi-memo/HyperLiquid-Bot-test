# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T05:23:00.154579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0309` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0231` n `13`; crypto_alt avg `-0.3809` n `240`; crypto_major avg `-0.5859` n `8`; equity avg `-0.1287` n `188`; fx avg `-0.0152` n `6`; index avg `-0.0086` n `27`; metal avg `0.0699` n `21`; unknown avg `61.2594` n `1292`
- 1h: commodity avg `-0.0185` n `13`; crypto_alt avg `-0.9228` n `240`; crypto_major avg `-1.047` n `8`; equity avg `-0.2396` n `188`; fx avg `-0.0176` n `6`; index avg `-0.0161` n `27`; metal avg `0.0273` n `21`; unknown avg `2.7546` n `1264`
- 4h: commodity avg `-0.0474` n `13`; crypto_alt avg `-0.0064` n `240`; crypto_major avg `0.107` n `8`; equity avg `-0.9542` n `188`; fx avg `0.0185` n `6`; index avg `-0.0817` n `27`; metal avg `-0.048` n `21`; unknown avg `2.796` n `1246`
- 24h: commodity avg `0.1676` n `13`; crypto_alt avg `-2.4717` n `240`; crypto_major avg `-1.5213` n `8`; equity avg `-1.9658` n `187`; fx avg `0.0428` n `6`; index avg `-0.1842` n `27`; metal avg `-0.4929` n `21`; unknown avg `1.1328` n `800`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
