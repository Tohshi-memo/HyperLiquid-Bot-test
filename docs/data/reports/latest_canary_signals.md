# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T19:22:35.643895+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0149` n `13`; crypto_alt avg `-0.2537` n `240`; crypto_major avg `-0.0522` n `8`; equity avg `0.0822` n `168`; fx avg `-0.0118` n `6`; index avg `0.0066` n `27`; metal avg `0.0112` n `21`; unknown avg `1.1898` n `1264`
- 1h: commodity avg `0.0073` n `13`; crypto_alt avg `0.3732` n `240`; crypto_major avg `0.6729` n `8`; equity avg `0.3962` n `168`; fx avg `0.0073` n `6`; index avg `0.0259` n `27`; metal avg `0.0756` n `21`; unknown avg `171.8727` n `1246`
- 4h: commodity avg `-0.1222` n `13`; crypto_alt avg `0.6369` n `240`; crypto_major avg `0.4694` n `8`; equity avg `1.6137` n `168`; fx avg `0.0684` n `6`; index avg `0.1536` n `27`; metal avg `0.067` n `21`; unknown avg `173.4114` n `1216`
- 24h: commodity avg `1.304` n `13`; crypto_alt avg `3.4794` n `240`; crypto_major avg `3.7822` n `8`; equity avg `3.3096` n `168`; fx avg `0.0855` n `6`; index avg `0.2383` n `27`; metal avg `0.0707` n `21`; unknown avg `46.8472` n `1086`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
