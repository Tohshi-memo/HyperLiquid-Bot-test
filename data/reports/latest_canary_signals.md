# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T02:07:28.364030+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `-0.0986` n `240`; crypto_major avg `-0.0358` n `8`; equity avg `-0.0705` n `188`; fx avg `0.0256` n `6`; index avg `0.0013` n `27`; metal avg `0.0395` n `21`; unknown avg `0.7243` n `1272`
- 1h: commodity avg `-0.0842` n `13`; crypto_alt avg `0.2772` n `240`; crypto_major avg `0.2637` n `8`; equity avg `0.3992` n `188`; fx avg `0.0191` n `6`; index avg `0.0442` n `27`; metal avg `0.1345` n `21`; unknown avg `3.1539` n `1278`
- 4h: commodity avg `-0.0852` n `13`; crypto_alt avg `-0.2581` n `240`; crypto_major avg `-0.2194` n `8`; equity avg `0.0646` n `188`; fx avg `0.0374` n `6`; index avg `-0.0218` n `27`; metal avg `0.0474` n `21`; unknown avg `6.0764` n `1248`
- 24h: commodity avg `0.1438` n `13`; crypto_alt avg `-2.2586` n `240`; crypto_major avg `-1.8537` n `8`; equity avg `0.1565` n `187`; fx avg `-0.0331` n `6`; index avg `0.042` n `27`; metal avg `-0.3103` n `21`; unknown avg `0.4084` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
