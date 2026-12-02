# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T00:22:38.845719+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.0125` n `240`; crypto_major avg `-0.0244` n `8`; equity avg `-0.0283` n `168`; fx avg `0.0099` n `6`; index avg `0.0048` n `27`; metal avg `-0.0054` n `21`; unknown avg `-0.039` n `1266`
- 1h: commodity avg `0.017` n `13`; crypto_alt avg `-0.0943` n `240`; crypto_major avg `0.1518` n `8`; equity avg `0.2306` n `168`; fx avg `-0.0217` n `6`; index avg `0.069` n `27`; metal avg `-0.0843` n `21`; unknown avg `134.2762` n `1252`
- 4h: commodity avg `0.002` n `13`; crypto_alt avg `-1.2396` n `240`; crypto_major avg `-0.9361` n `8`; equity avg `-0.6934` n `168`; fx avg `-0.0148` n `6`; index avg `0.024` n `27`; metal avg `-0.1635` n `21`; unknown avg `13.8516` n `1196`
- 24h: commodity avg `1.245` n `13`; crypto_alt avg `0.6074` n `240`; crypto_major avg `0.641` n `8`; equity avg `1.9485` n `168`; fx avg `0.0983` n `6`; index avg `0.2805` n `27`; metal avg `0.0476` n `21`; unknown avg `1.0029` n `1078`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0532`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0506`, n `668`, weak_sample_signal
