# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T22:37:46.171726+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3207` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `-1.0898` n `240`; crypto_major avg `-0.9891` n `8`; equity avg `-0.2099` n `170`; fx avg `0.0031` n `6`; index avg `-0.0149` n `27`; metal avg `-0.0004` n `21`; unknown avg `1.0995` n `1285`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `-0.7737` n `240`; crypto_major avg `-0.6016` n `8`; equity avg `-0.2135` n `170`; fx avg `-0.033` n `6`; index avg `-0.011` n `27`; metal avg `0.003` n `21`; unknown avg `1.3813` n `1253`
- 4h: commodity avg `-0.0269` n `13`; crypto_alt avg `-1.6005` n `240`; crypto_major avg `-1.3429` n `8`; equity avg `-0.2602` n `170`; fx avg `-0.0389` n `6`; index avg `-0.0222` n `27`; metal avg `-0.0048` n `21`; unknown avg `219.0724` n `1099`
- 24h: commodity avg `-0.0232` n `13`; crypto_alt avg `-3.2823` n `240`; crypto_major avg `-2.0239` n `8`; equity avg `-0.6794` n `170`; fx avg `-0.0477` n `6`; index avg `-0.0418` n `27`; metal avg `-0.0166` n `21`; unknown avg `-0.1061` n `1020`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
