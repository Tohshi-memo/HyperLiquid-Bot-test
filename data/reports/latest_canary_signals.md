# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T11:52:29.031119+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `0.0074` n `240`; crypto_major avg `0.0596` n `8`; equity avg `0.0012` n `198`; fx avg `-0.0012` n `6`; index avg `-0.004` n `27`; metal avg `-0.002` n `21`; unknown avg `-0.021` n `1374`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `0.0937` n `240`; crypto_major avg `0.0115` n `8`; equity avg `0.0136` n `198`; fx avg `-0.005` n `6`; index avg `-0.0046` n `27`; metal avg `0.0026` n `21`; unknown avg `-0.1241` n `1358`
- 4h: commodity avg `-0.0358` n `13`; crypto_alt avg `-0.198` n `240`; crypto_major avg `0.1459` n `8`; equity avg `0.0568` n `198`; fx avg `-0.0099` n `6`; index avg `0.0015` n `27`; metal avg `0.0139` n `21`; unknown avg `6.0029` n `1292`
- 24h: commodity avg `0.0457` n `13`; crypto_alt avg `-1.5329` n `240`; crypto_major avg `-2.0328` n `8`; equity avg `-0.2666` n `198`; fx avg `0.0119` n `6`; index avg `-0.0375` n `27`; metal avg `0.0243` n `21`; unknown avg `9.6801` n `1040`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
