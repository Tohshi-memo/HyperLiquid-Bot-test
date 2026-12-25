# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T10:52:35.794953+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0116` n `13`; crypto_alt avg `-0.1783` n `240`; crypto_major avg `-0.1774` n `8`; equity avg `0.0125` n `198`; fx avg `-0.0005` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0014` n `21`; unknown avg `-0.0658` n `1366`
- 1h: commodity avg `0.0193` n `13`; crypto_alt avg `0.2624` n `240`; crypto_major avg `0.5528` n `8`; equity avg `0.1175` n `198`; fx avg `-0.0143` n `6`; index avg `0.014` n `27`; metal avg `0.0039` n `21`; unknown avg `0.3845` n `1350`
- 4h: commodity avg `-0.0152` n `13`; crypto_alt avg `1.0764` n `240`; crypto_major avg `1.1889` n `8`; equity avg `0.0005` n `198`; fx avg `-0.0001` n `6`; index avg `-0.0123` n `27`; metal avg `0.0205` n `21`; unknown avg `18.3739` n `1288`
- 24h: commodity avg `-0.3724` n `13`; crypto_alt avg `1.9951` n `240`; crypto_major avg `2.6788` n `8`; equity avg `0.2255` n `198`; fx avg `0.0311` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0383` n `21`; unknown avg `0.6169` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
