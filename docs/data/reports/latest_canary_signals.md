# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T16:07:33.118084+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `-0.2185` n `240`; crypto_major avg `-0.1786` n `8`; equity avg `-0.0558` n `170`; fx avg `-0.0023` n `6`; index avg `0.0041` n `27`; metal avg `-0.0051` n `21`; unknown avg `2.0501` n `1257`
- 1h: commodity avg `0.0085` n `13`; crypto_alt avg `-0.3652` n `240`; crypto_major avg `0.0555` n `8`; equity avg `0.0173` n `170`; fx avg `0.0001` n `6`; index avg `0.0067` n `27`; metal avg `-0.0046` n `21`; unknown avg `0.4444` n `1257`
- 4h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.4922` n `240`; crypto_major avg `-0.7229` n `8`; equity avg `-0.0864` n `170`; fx avg `0.0176` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0044` n `21`; unknown avg `0.6275` n `1257`
- 24h: commodity avg `0.0498` n `13`; crypto_alt avg `-1.7745` n `240`; crypto_major avg `-1.2225` n `8`; equity avg `-0.6261` n `170`; fx avg `0.0009` n `6`; index avg `-0.0394` n `27`; metal avg `-0.0392` n `21`; unknown avg `2.7038` n `1002`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
