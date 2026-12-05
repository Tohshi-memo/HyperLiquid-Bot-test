# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T08:22:27.461882+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0029` n `13`; crypto_alt avg `0.4737` n `240`; crypto_major avg `0.4761` n `8`; equity avg `0.0772` n `169`; fx avg `-0.0051` n `6`; index avg `0.0051` n `27`; metal avg `0.0162` n `21`; unknown avg `0.2491` n `1225`
- 1h: commodity avg `-0.0138` n `13`; crypto_alt avg `0.1161` n `240`; crypto_major avg `-0.1444` n `8`; equity avg `0.0018` n `169`; fx avg `-0.0145` n `6`; index avg `0.006` n `27`; metal avg `-0.012` n `21`; unknown avg `2.6673` n `1219`
- 4h: commodity avg `0.0495` n `13`; crypto_alt avg `0.9283` n `240`; crypto_major avg `1.3391` n `8`; equity avg `0.1731` n `169`; fx avg `-0.0126` n `6`; index avg `0.0062` n `27`; metal avg `-0.0368` n `21`; unknown avg `2.837` n `1202`
- 24h: commodity avg `-0.5783` n `13`; crypto_alt avg `-9.2464` n `240`; crypto_major avg `-9.0127` n `8`; equity avg `-0.6655` n `169`; fx avg `-0.0348` n `6`; index avg `-0.08` n `27`; metal avg `1.0934` n `21`; unknown avg `16.1561` n `1021`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
