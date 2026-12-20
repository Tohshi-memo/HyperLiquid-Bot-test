# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T17:37:30.940402+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.322` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0057` n `13`; crypto_alt avg `-0.0053` n `240`; crypto_major avg `0.0833` n `8`; equity avg `-0.0024` n `170`; fx avg `0.0` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0022` n `21`; unknown avg `2.6512` n `1285`
- 1h: commodity avg `0.0137` n `13`; crypto_alt avg `0.0724` n `240`; crypto_major avg `0.33` n `8`; equity avg `0.0531` n `170`; fx avg `0.001` n `6`; index avg `0.0017` n `27`; metal avg `0.0047` n `21`; unknown avg `0.2294` n `1249`
- 4h: commodity avg `0.0051` n `13`; crypto_alt avg `-1.2101` n `240`; crypto_major avg `-1.3253` n `8`; equity avg `-0.2006` n `170`; fx avg `0.012` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0242` n `21`; unknown avg `0.3651` n `1231`
- 24h: commodity avg `0.0721` n `13`; crypto_alt avg `-0.4465` n `240`; crypto_major avg `0.5568` n `8`; equity avg `-0.3181` n `170`; fx avg `0.0016` n `6`; index avg `-0.005` n `27`; metal avg `-0.004` n `21`; unknown avg `-0.0077` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
