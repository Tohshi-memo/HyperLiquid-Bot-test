# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T13:07:31.661972+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0039` n `13`; crypto_alt avg `0.0697` n `240`; crypto_major avg `0.1446` n `8`; equity avg `0.0416` n `198`; fx avg `-0.0019` n `6`; index avg `0.0067` n `27`; metal avg `0.045` n `21`; unknown avg `1.58` n `1350`
- 1h: commodity avg `-0.098` n `13`; crypto_alt avg `0.1002` n `240`; crypto_major avg `0.1598` n `8`; equity avg `-0.0963` n `198`; fx avg `-0.0017` n `6`; index avg `-0.0037` n `27`; metal avg `0.0109` n `21`; unknown avg `1.0772` n `1348`
- 4h: commodity avg `-0.0025` n `13`; crypto_alt avg `0.2788` n `240`; crypto_major avg `0.1125` n `8`; equity avg `0.098` n `198`; fx avg `0.0365` n `6`; index avg `0.0323` n `27`; metal avg `-0.1269` n `21`; unknown avg `0.6258` n `1336`
- 24h: commodity avg `-0.4356` n `13`; crypto_alt avg `2.0686` n `240`; crypto_major avg `2.3646` n `8`; equity avg `1.9634` n `197`; fx avg `0.017` n `6`; index avg `0.1154` n `27`; metal avg `0.5699` n `21`; unknown avg `24.343` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
