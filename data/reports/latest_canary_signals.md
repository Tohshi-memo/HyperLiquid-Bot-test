# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T12:22:32.937465+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.0738` n `240`; crypto_major avg `-0.145` n `8`; equity avg `-0.0142` n `198`; fx avg `0.0` n `6`; index avg `0.0017` n `27`; metal avg `0.0` n `21`; unknown avg `0.0992` n `1374`
- 1h: commodity avg `-0.0084` n `13`; crypto_alt avg `0.0049` n `240`; crypto_major avg `-0.1453` n `8`; equity avg `-0.0071` n `198`; fx avg `-0.0015` n `6`; index avg `-0.0002` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.2178` n `1346`
- 4h: commodity avg `-0.0433` n `13`; crypto_alt avg `-0.1048` n `240`; crypto_major avg `0.0795` n `8`; equity avg `0.0242` n `198`; fx avg `-0.0081` n `6`; index avg `0.0046` n `27`; metal avg `0.0104` n `21`; unknown avg `7.9428` n `1332`
- 24h: commodity avg `-0.095` n `13`; crypto_alt avg `-1.5099` n `240`; crypto_major avg `-2.0403` n `8`; equity avg `-0.2646` n `198`; fx avg `0.023` n `6`; index avg `-0.0348` n `27`; metal avg `0.0053` n `21`; unknown avg `258.5339` n `1043`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
