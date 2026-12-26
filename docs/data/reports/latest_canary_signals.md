# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T10:37:34.745925+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `-0.1035` n `240`; crypto_major avg `0.0472` n `8`; equity avg `0.0034` n `198`; fx avg `-0.001` n `6`; index avg `0.0005` n `27`; metal avg `0.0002` n `21`; unknown avg `0.2083` n `1372`
- 1h: commodity avg `0.0063` n `13`; crypto_alt avg `-0.3627` n `240`; crypto_major avg `-0.213` n `8`; equity avg `-0.0265` n `198`; fx avg `0.0025` n `6`; index avg `-0.0014` n `27`; metal avg `-0.003` n `21`; unknown avg `14.2472` n `1358`
- 4h: commodity avg `-0.0266` n `13`; crypto_alt avg `-0.7755` n `240`; crypto_major avg `0.0633` n `8`; equity avg `0.0295` n `198`; fx avg `-0.0001` n `6`; index avg `0.0067` n `27`; metal avg `0.0168` n `21`; unknown avg `10.9674` n `1276`
- 24h: commodity avg `0.0759` n `13`; crypto_alt avg `-2.2767` n `240`; crypto_major avg `-2.82` n `8`; equity avg `-0.272` n `198`; fx avg `0.0114` n `6`; index avg `-0.0218` n `27`; metal avg `0.0255` n `21`; unknown avg `8.1059` n `1040`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
