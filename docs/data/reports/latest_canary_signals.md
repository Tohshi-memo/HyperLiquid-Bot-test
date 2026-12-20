# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T21:52:33.568466+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0248` n `13`; crypto_alt avg `0.3148` n `240`; crypto_major avg `0.2664` n `8`; equity avg `0.0404` n `170`; fx avg `-0.0021` n `6`; index avg `0.0011` n `27`; metal avg `0.0017` n `21`; unknown avg `1.7853` n `1283`
- 1h: commodity avg `0.0266` n `13`; crypto_alt avg `-0.5768` n `240`; crypto_major avg `-0.6837` n `8`; equity avg `-0.2009` n `170`; fx avg `-0.0084` n `6`; index avg `-0.0243` n `27`; metal avg `-0.0152` n `21`; unknown avg `178.5925` n `1135`
- 4h: commodity avg `-0.036` n `13`; crypto_alt avg `-0.7983` n `240`; crypto_major avg `-0.6697` n `8`; equity avg `-0.073` n `170`; fx avg `-0.008` n `6`; index avg `-0.0109` n `27`; metal avg `-0.0085` n `21`; unknown avg `180.3006` n `1113`
- 24h: commodity avg `0.0116` n `13`; crypto_alt avg `-2.1199` n `240`; crypto_major avg `-1.3468` n `8`; equity avg `-0.5016` n `170`; fx avg `-0.0153` n `6`; index avg `-0.0337` n `27`; metal avg `-0.0231` n `21`; unknown avg `-0.2284` n `1032`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
