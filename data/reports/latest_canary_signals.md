# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T01:22:30.839265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.027` n `13`; crypto_alt avg `0.0926` n `240`; crypto_major avg `0.0745` n `8`; equity avg `0.1872` n `196`; fx avg `-0.0128` n `6`; index avg `0.023` n `27`; metal avg `-0.019` n `21`; unknown avg `0.0019` n `1368`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `-0.0301` n `240`; crypto_major avg `0.0116` n `8`; equity avg `-0.3047` n `196`; fx avg `0.0238` n `6`; index avg `-0.0484` n `27`; metal avg `-0.0892` n `21`; unknown avg `0.6938` n `1348`
- 4h: commodity avg `-0.04` n `13`; crypto_alt avg `0.3131` n `240`; crypto_major avg `0.5876` n `8`; equity avg `-0.3217` n `196`; fx avg `-0.015` n `6`; index avg `-0.0507` n `27`; metal avg `-0.0997` n `21`; unknown avg `188.3952` n `1320`
- 24h: commodity avg `-0.6918` n `13`; crypto_alt avg `0.3498` n `240`; crypto_major avg `-0.1465` n `8`; equity avg `1.0219` n `196`; fx avg `-0.0602` n `6`; index avg `0.0693` n `27`; metal avg `0.2131` n `21`; unknown avg `1.2802` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
