# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T09:22:26.880734+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0022` n `13`; crypto_alt avg `0.0196` n `240`; crypto_major avg `0.0429` n `8`; equity avg `-0.0094` n `198`; fx avg `-0.0017` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0003` n `21`; unknown avg `-0.0207` n `1364`
- 1h: commodity avg `-0.0425` n `13`; crypto_alt avg `0.068` n `240`; crypto_major avg `0.0504` n `8`; equity avg `0.0045` n `198`; fx avg `-0.0058` n `6`; index avg `0.0012` n `27`; metal avg `0.0074` n `21`; unknown avg `-0.1856` n `1346`
- 4h: commodity avg `-0.0379` n `13`; crypto_alt avg `-0.0782` n `240`; crypto_major avg `0.4091` n `8`; equity avg `0.0835` n `198`; fx avg `-0.0127` n `6`; index avg `0.002` n `27`; metal avg `0.0139` n `21`; unknown avg `-0.2425` n `1256`
- 24h: commodity avg `0.0503` n `13`; crypto_alt avg `-1.1434` n `240`; crypto_major avg `-1.6527` n `8`; equity avg `-0.1499` n `198`; fx avg `-0.0095` n `6`; index avg `-0.0085` n `27`; metal avg `0.0339` n `21`; unknown avg `7.7538` n `1038`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
