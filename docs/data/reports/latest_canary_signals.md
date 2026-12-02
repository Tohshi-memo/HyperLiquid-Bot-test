# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T16:22:49.471725+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.1544` n `240`; crypto_major avg `-0.2072` n `8`; equity avg `-0.4726` n `168`; fx avg `-0.0158` n `6`; index avg `-0.0406` n `27`; metal avg `-0.0726` n `21`; unknown avg `3.9162` n `1257`
- 1h: commodity avg `-0.2274` n `13`; crypto_alt avg `-0.1195` n `240`; crypto_major avg `0.0584` n `8`; equity avg `0.0681` n `168`; fx avg `-0.0451` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0246` n `21`; unknown avg `3.7892` n `1245`
- 4h: commodity avg `-0.3028` n `13`; crypto_alt avg `-0.4798` n `240`; crypto_major avg `-0.853` n `8`; equity avg `0.4412` n `168`; fx avg `-0.1238` n `6`; index avg `-0.0189` n `27`; metal avg `0.2847` n `21`; unknown avg `0.3019` n `1245`
- 24h: commodity avg `-0.0393` n `13`; crypto_alt avg `-1.4105` n `240`; crypto_major avg `-1.5092` n `8`; equity avg `-0.6498` n `168`; fx avg `-0.0073` n `6`; index avg `-0.0489` n `27`; metal avg `0.6757` n `21`; unknown avg `5.6201` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0521`, n `668`, weak_sample_signal
