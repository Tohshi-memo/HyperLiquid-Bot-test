# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T11:22:50.718085+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `-0.1144` n `240`; crypto_major avg `0.021` n `8`; equity avg `-0.0196` n `198`; fx avg `0.0019` n `6`; index avg `0.0` n `27`; metal avg `-0.001` n `21`; unknown avg `-0.3067` n `1368`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `-0.1257` n `240`; crypto_major avg `0.0046` n `8`; equity avg `0.0478` n `198`; fx avg `-0.0036` n `6`; index avg `0.0108` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.3856` n `1348`
- 4h: commodity avg `-0.0487` n `13`; crypto_alt avg `0.5155` n `240`; crypto_major avg `0.6267` n `8`; equity avg `0.0219` n `198`; fx avg `-0.0123` n `6`; index avg `0.003` n `27`; metal avg `0.0138` n `21`; unknown avg `16.9007` n `1292`
- 24h: commodity avg `-0.4393` n `13`; crypto_alt avg `1.7109` n `240`; crypto_major avg `2.4787` n `8`; equity avg `0.1398` n `198`; fx avg `0.0196` n `6`; index avg `-0.0182` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.5746` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1295`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
