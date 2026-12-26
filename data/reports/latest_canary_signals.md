# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T11:37:35.376077+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.0263` n `240`; crypto_major avg `-0.1252` n `8`; equity avg `-0.0023` n `198`; fx avg `-0.0006` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0007` n `21`; unknown avg `-0.0523` n `1376`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `0.2672` n `240`; crypto_major avg `0.2517` n `8`; equity avg `0.0449` n `198`; fx avg `-0.0038` n `6`; index avg `0.0007` n `27`; metal avg `0.0068` n `21`; unknown avg `0.2383` n `1356`
- 4h: commodity avg `-0.039` n `13`; crypto_alt avg `-0.1226` n `240`; crypto_major avg `0.3581` n `8`; equity avg `0.0864` n `198`; fx avg `-0.0035` n `6`; index avg `0.0078` n `27`; metal avg `0.0233` n `21`; unknown avg `135.0472` n `1280`
- 24h: commodity avg `0.0774` n `13`; crypto_alt avg `-1.5134` n `240`; crypto_major avg `-2.0296` n `8`; equity avg `-0.2639` n `198`; fx avg `0.0177` n `6`; index avg `-0.0329` n `27`; metal avg `0.0317` n `21`; unknown avg `162.8382` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
