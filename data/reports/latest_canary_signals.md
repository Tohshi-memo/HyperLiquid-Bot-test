# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T10:22:29.202801+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0075` n `13`; crypto_alt avg `0.0615` n `240`; crypto_major avg `0.2463` n `8`; equity avg `0.0429` n `198`; fx avg `0.0048` n `6`; index avg `0.0025` n `27`; metal avg `0.0026` n `21`; unknown avg `0.1051` n `1372`
- 1h: commodity avg `-0.0009` n `13`; crypto_alt avg `-0.313` n `240`; crypto_major avg `-0.2489` n `8`; equity avg `-0.0239` n `198`; fx avg `0.0035` n `6`; index avg `0.0023` n `27`; metal avg `-0.0017` n `21`; unknown avg `8.8006` n `1354`
- 4h: commodity avg `-0.0482` n `13`; crypto_alt avg `-0.6842` n `240`; crypto_major avg `0.0039` n `8`; equity avg `0.0224` n `198`; fx avg `0.001` n `6`; index avg `0.0068` n `27`; metal avg `0.0148` n `21`; unknown avg `9.0344` n `1276`
- 24h: commodity avg `0.0695` n `13`; crypto_alt avg `-1.7376` n `240`; crypto_major avg `-2.2733` n `8`; equity avg `-0.2153` n `198`; fx avg `0.0157` n `6`; index avg `-0.0136` n `27`; metal avg `0.0278` n `21`; unknown avg `7.7883` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
