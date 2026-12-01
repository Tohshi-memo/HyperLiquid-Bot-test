# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T09:52:27.797467+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0334` n `13`; crypto_alt avg `-0.1468` n `239`; crypto_major avg `-0.1626` n `8`; equity avg `-0.2067` n `168`; fx avg `0.0068` n `6`; index avg `-0.0243` n `27`; metal avg `-0.0727` n `21`; unknown avg `0.1536` n `1267`
- 1h: commodity avg `-0.1305` n `13`; crypto_alt avg `0.3825` n `239`; crypto_major avg `0.3332` n `8`; equity avg `0.2871` n `168`; fx avg `0.001` n `6`; index avg `0.0035` n `27`; metal avg `-0.008` n `21`; unknown avg `2.0657` n `1255`
- 4h: commodity avg `-0.0016` n `13`; crypto_alt avg `0.1789` n `239`; crypto_major avg `0.226` n `8`; equity avg `0.0764` n `168`; fx avg `0.1158` n `6`; index avg `-0.0217` n `27`; metal avg `0.2044` n `21`; unknown avg `3.9803` n `1221`
- 24h: commodity avg `-0.2719` n `13`; crypto_alt avg `2.9862` n `239`; crypto_major avg `2.7252` n `8`; equity avg `1.9689` n `168`; fx avg `-0.0211` n `6`; index avg `0.154` n `27`; metal avg `0.0107` n `21`; unknown avg `46.9228` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.0462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0461`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0454`, n `668`, weak_sample_signal
