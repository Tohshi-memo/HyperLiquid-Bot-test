# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T03:37:33.247381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `0.1206` n `240`; crypto_major avg `0.0117` n `8`; equity avg `-0.0018` n `198`; fx avg `0.0008` n `6`; index avg `0.0003` n `27`; metal avg `0.0038` n `21`; unknown avg `0.1464` n `1374`
- 1h: commodity avg `-0.0192` n `13`; crypto_alt avg `-0.2277` n `240`; crypto_major avg `-0.8155` n `8`; equity avg `-0.0744` n `198`; fx avg `0.0018` n `6`; index avg `-0.003` n `27`; metal avg `-0.0201` n `21`; unknown avg `4.9821` n `1350`
- 4h: commodity avg `-0.0471` n `13`; crypto_alt avg `0.0943` n `240`; crypto_major avg `-0.9044` n `8`; equity avg `-0.1268` n `198`; fx avg `0.0162` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0539` n `21`; unknown avg `1.885` n `1320`
- 24h: commodity avg `0.0732` n `13`; crypto_alt avg `0.2908` n `240`; crypto_major avg `-0.28` n `8`; equity avg `-0.2388` n `198`; fx avg `0.0242` n `6`; index avg `-0.0345` n `27`; metal avg `0.0548` n `21`; unknown avg `161.4314` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
