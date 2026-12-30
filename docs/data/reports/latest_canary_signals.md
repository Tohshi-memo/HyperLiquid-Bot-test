# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T04:52:31.431248+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `0.226` n `240`; crypto_major avg `0.0685` n `8`; equity avg `0.0099` n `206`; fx avg `-0.0257` n `6`; index avg `-0.0018` n `27`; metal avg `0.062` n `21`; unknown avg `0.7182` n `1504`
- 1h: commodity avg `-0.1252` n `13`; crypto_alt avg `0.624` n `240`; crypto_major avg `0.0236` n `8`; equity avg `-0.0295` n `206`; fx avg `-0.0354` n `6`; index avg `0.0071` n `27`; metal avg `0.0155` n `21`; unknown avg `1.1698` n `1456`
- 4h: commodity avg `-0.2171` n `13`; crypto_alt avg `0.3739` n `240`; crypto_major avg `-0.2962` n `8`; equity avg `-0.0067` n `206`; fx avg `-0.0279` n `6`; index avg `0.0125` n `27`; metal avg `-0.0558` n `21`; unknown avg `377.8687` n `1458`
- 24h: commodity avg `-0.6807` n `13`; crypto_alt avg `-0.5344` n `240`; crypto_major avg `-2.6977` n `8`; equity avg `-1.6072` n `206`; fx avg `-0.1174` n `6`; index avg `-0.0699` n `27`; metal avg `-0.5458` n `21`; unknown avg `5.6351` n `1086`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1488`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
