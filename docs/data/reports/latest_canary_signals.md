# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T03:52:35.156164+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1248` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.09` n `240`; crypto_major avg `-0.0705` n `8`; equity avg `-0.0743` n `170`; fx avg `-0.0086` n `6`; index avg `-0.0068` n `27`; metal avg `0.0345` n `21`; unknown avg `0.0689` n `1287`
- 1h: commodity avg `-0.0676` n `13`; crypto_alt avg `0.0943` n `240`; crypto_major avg `-0.0706` n `8`; equity avg `0.3781` n `170`; fx avg `-0.0247` n `6`; index avg `0.0128` n `27`; metal avg `0.027` n `21`; unknown avg `0.0929` n `1265`
- 4h: commodity avg `0.1007` n `13`; crypto_alt avg `-0.57` n `240`; crypto_major avg `-1.1231` n `8`; equity avg `0.3689` n `170`; fx avg `-0.0706` n `6`; index avg `0.0017` n `27`; metal avg `-0.1463` n `21`; unknown avg `1.6384` n `1239`
- 24h: commodity avg `0.0405` n `13`; crypto_alt avg `-2.055` n `240`; crypto_major avg `-1.1343` n `8`; equity avg `0.5401` n `170`; fx avg `-0.0955` n `6`; index avg `0.0405` n `27`; metal avg `0.1078` n `21`; unknown avg `1.5628` n `984`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
