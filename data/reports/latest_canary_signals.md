# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T06:48:35.031596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.0774` n `240`; crypto_major avg `-0.0575` n `8`; equity avg `-0.0124` n `198`; fx avg `-0.0013` n `6`; index avg `0.0006` n `27`; metal avg `0.0017` n `21`; unknown avg `-0.1172` n `1374`
- 1h: commodity avg `-0.0089` n `13`; crypto_alt avg `0.0584` n `240`; crypto_major avg `-0.0548` n `8`; equity avg `-0.0017` n `198`; fx avg `-0.0013` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0019` n `21`; unknown avg `1.0158` n `1340`
- 4h: commodity avg `0.0065` n `13`; crypto_alt avg `-0.4699` n `240`; crypto_major avg `-0.9032` n `8`; equity avg `-0.0773` n `198`; fx avg `-0.0081` n `6`; index avg `-0.0141` n `27`; metal avg `-0.013` n `21`; unknown avg `-0.177` n `1316`
- 24h: commodity avg `0.0798` n `13`; crypto_alt avg `-0.3723` n `240`; crypto_major avg `-1.6207` n `8`; equity avg `-0.3272` n `198`; fx avg `0.0106` n `6`; index avg `-0.0398` n `27`; metal avg `0.0324` n `21`; unknown avg `7.4963` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1183`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `669`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0852`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `669`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `669`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `669`, weak_sample_signal
