# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T09:37:26.932215+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.0536` n `240`; crypto_major avg `0.0112` n `8`; equity avg `0.006` n `198`; fx avg `0.0` n `6`; index avg `0.0042` n `27`; metal avg `0.0015` n `21`; unknown avg `0.02` n `1372`
- 1h: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.0205` n `240`; crypto_major avg `0.1189` n `8`; equity avg `0.0175` n `198`; fx avg `-0.0053` n `6`; index avg `0.0054` n `27`; metal avg `0.008` n `21`; unknown avg `-0.1094` n `1348`
- 4h: commodity avg `-0.0444` n `13`; crypto_alt avg `-0.2283` n `240`; crypto_major avg `0.3281` n `8`; equity avg `0.0757` n `198`; fx avg `-0.0121` n `6`; index avg `0.0077` n `27`; metal avg `0.0161` n `21`; unknown avg `-0.3719` n `1258`
- 24h: commodity avg `0.062` n `13`; crypto_alt avg `-1.3266` n `240`; crypto_major avg `-1.7523` n `8`; equity avg `-0.1198` n `198`; fx avg `-0.0048` n `6`; index avg `-0.0022` n `27`; metal avg `0.0351` n `21`; unknown avg `7.6971` n `1040`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
