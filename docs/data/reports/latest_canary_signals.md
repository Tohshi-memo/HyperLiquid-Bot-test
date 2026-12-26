# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T03:22:31.248024+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `-0.0964` n `240`; crypto_major avg `0.0061` n `8`; equity avg `0.0218` n `198`; fx avg `0.0024` n `6`; index avg `-0.002` n `27`; metal avg `-0.0065` n `21`; unknown avg `-0.0408` n `1374`
- 1h: commodity avg `-0.0295` n `13`; crypto_alt avg `-0.38` n `240`; crypto_major avg `-0.8259` n `8`; equity avg `-0.1003` n `198`; fx avg `0.0073` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0244` n `21`; unknown avg `5.7744` n `1350`
- 4h: commodity avg `-0.0602` n `13`; crypto_alt avg `0.1022` n `240`; crypto_major avg `-0.9005` n `8`; equity avg `-0.1107` n `198`; fx avg `0.0139` n `6`; index avg `-0.0047` n `27`; metal avg `-0.0472` n `21`; unknown avg `1.5865` n `1320`
- 24h: commodity avg `0.0681` n `13`; crypto_alt avg `0.2211` n `240`; crypto_major avg `-0.3878` n `8`; equity avg `-0.2417` n `198`; fx avg `0.0218` n `6`; index avg `-0.036` n `27`; metal avg `0.0511` n `21`; unknown avg `10.3485` n `1066`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
