# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T19:22:33.390899+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `0.2463` n `240`; crypto_major avg `0.1705` n `8`; equity avg `0.0035` n `206`; fx avg `0.0` n `6`; index avg `0.001` n `27`; metal avg `0.002` n `21`; unknown avg `1.3379` n `1371`
- 1h: commodity avg `0.0044` n `13`; crypto_alt avg `0.0955` n `240`; crypto_major avg `-0.1068` n `8`; equity avg `0.0126` n `206`; fx avg `-0.0034` n `6`; index avg `0.003` n `27`; metal avg `-0.0033` n `21`; unknown avg `2.215` n `1341`
- 4h: commodity avg `0.0337` n `13`; crypto_alt avg `-0.1864` n `240`; crypto_major avg `-0.0393` n `8`; equity avg `0.0377` n `203`; fx avg `0.0031` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0098` n `21`; unknown avg `-0.1646` n `1285`
- 24h: commodity avg `-0.0629` n `13`; crypto_alt avg `-0.1505` n `240`; crypto_major avg `-0.1572` n `8`; equity avg `-0.0478` n `203`; fx avg `0.0528` n `6`; index avg `-0.0027` n `27`; metal avg `-0.018` n `21`; unknown avg `117.581` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
