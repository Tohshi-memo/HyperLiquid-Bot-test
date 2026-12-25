# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T13:52:27.588065+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0375` n `13`; crypto_alt avg `0.1061` n `240`; crypto_major avg `0.2319` n `8`; equity avg `0.044` n `198`; fx avg `-0.007` n `6`; index avg `0.0043` n `27`; metal avg `0.0059` n `21`; unknown avg `0.2223` n `1370`
- 1h: commodity avg `0.0868` n `13`; crypto_alt avg `-0.6734` n `240`; crypto_major avg `-0.8724` n `8`; equity avg `-0.1255` n `198`; fx avg `-0.0107` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0267` n `21`; unknown avg `2.4252` n `1356`
- 4h: commodity avg `0.274` n `13`; crypto_alt avg `-0.8655` n `240`; crypto_major avg `-0.6584` n `8`; equity avg `0.0273` n `198`; fx avg `-0.043` n `6`; index avg `0.0102` n `27`; metal avg `0.0162` n `21`; unknown avg `9.7518` n `1342`
- 24h: commodity avg `0.0206` n `13`; crypto_alt avg `0.6986` n `240`; crypto_major avg `1.2703` n `8`; equity avg `0.1399` n `198`; fx avg `-0.0261` n `6`; index avg `-0.04` n `27`; metal avg `0.0153` n `21`; unknown avg `0.5296` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0554`, n `668`, weak_sample_signal
