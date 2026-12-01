# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T10:07:28.274797+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0245` n `13`; crypto_alt avg `-0.0072` n `239`; crypto_major avg `-0.0516` n `8`; equity avg `0.4874` n `168`; fx avg `0.0159` n `6`; index avg `0.0485` n `27`; metal avg `0.0557` n `21`; unknown avg `-0.047` n `1253`
- 1h: commodity avg `-0.0206` n `13`; crypto_alt avg `0.0337` n `239`; crypto_major avg `-0.0561` n `8`; equity avg `0.5204` n `168`; fx avg `0.0322` n `6`; index avg `0.0344` n `27`; metal avg `0.017` n `21`; unknown avg `0.5141` n `1253`
- 4h: commodity avg `-0.048` n `13`; crypto_alt avg `0.234` n `239`; crypto_major avg `0.3777` n `8`; equity avg `0.8308` n `168`; fx avg `0.131` n `6`; index avg `0.0559` n `27`; metal avg `0.3042` n `21`; unknown avg `2.9175` n `1233`
- 24h: commodity avg `-0.2705` n `13`; crypto_alt avg `2.9706` n `239`; crypto_major avg `2.6085` n `8`; equity avg `2.689` n `168`; fx avg `0.01` n `6`; index avg `0.2156` n `27`; metal avg `0.0697` n `21`; unknown avg `46.9089` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0495`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0474`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.0465`, n `668`, weak_sample_signal
