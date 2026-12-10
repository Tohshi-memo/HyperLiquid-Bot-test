# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T15:07:38.651821+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3093` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.101` n `13`; crypto_alt avg `-1.0189` n `240`; crypto_major avg `-1.3417` n `8`; equity avg `-1.2687` n `169`; fx avg `0.0007` n `6`; index avg `-0.1461` n `27`; metal avg `-0.2674` n `21`; unknown avg `-0.0231` n `1258`
- 1h: commodity avg `0.113` n `13`; crypto_alt avg `-0.9923` n `240`; crypto_major avg `-1.3064` n `8`; equity avg `0.0282` n `169`; fx avg `-0.0171` n `6`; index avg `0.0029` n `27`; metal avg `-0.2296` n `21`; unknown avg `-0.0037` n `1256`
- 4h: commodity avg `0.642` n `13`; crypto_alt avg `-0.5128` n `240`; crypto_major avg `-0.4598` n `8`; equity avg `-0.1086` n `169`; fx avg `-0.0948` n `6`; index avg `-0.019` n `27`; metal avg `-0.2232` n `21`; unknown avg `-0.3925` n `1244`
- 24h: commodity avg `-0.0135` n `13`; crypto_alt avg `-1.9634` n `240`; crypto_major avg `-4.1855` n `8`; equity avg `-0.9924` n `169`; fx avg `-0.1315` n `6`; index avg `-0.1442` n `27`; metal avg `-0.5214` n `21`; unknown avg `76.4404` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1507`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
