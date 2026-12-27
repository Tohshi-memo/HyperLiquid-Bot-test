# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T11:22:31.391165+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.0933` n `240`; crypto_major avg `-0.1054` n `8`; equity avg `-0.0495` n `206`; fx avg `-0.0026` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.0597` n `1371`
- 1h: commodity avg `-0.002` n `13`; crypto_alt avg `-0.1273` n `240`; crypto_major avg `-0.0035` n `8`; equity avg `-0.1506` n `206`; fx avg `-0.0061` n `6`; index avg `0.0003` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.1897` n `1347`
- 4h: commodity avg `-0.0067` n `13`; crypto_alt avg `0.1356` n `240`; crypto_major avg `0.1206` n `8`; equity avg `-0.1005` n `206`; fx avg `0.006` n `6`; index avg `0.0071` n `27`; metal avg `0.0068` n `21`; unknown avg `1.3391` n `1301`
- 24h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.1821` n `240`; crypto_major avg `0.2612` n `8`; equity avg `0.4142` n `203`; fx avg `-0.0143` n `6`; index avg `0.0109` n `27`; metal avg `0.0472` n `21`; unknown avg `1.4903` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
