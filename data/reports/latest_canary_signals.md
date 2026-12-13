# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T06:52:27.978637+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.0776` n `240`; crypto_major avg `-0.1368` n `8`; equity avg `-0.0193` n `169`; fx avg `0.0005` n `6`; index avg `0.0012` n `27`; metal avg `-0.0088` n `21`; unknown avg `0.2436` n `1278`
- 1h: commodity avg `0.0037` n `13`; crypto_alt avg `0.1666` n `240`; crypto_major avg `0.0283` n `8`; equity avg `0.0524` n `169`; fx avg `-0.004` n `6`; index avg `0.0176` n `27`; metal avg `-0.0127` n `21`; unknown avg `161.8858` n `1234`
- 4h: commodity avg `0.0362` n `13`; crypto_alt avg `0.6274` n `240`; crypto_major avg `1.174` n `8`; equity avg `0.4041` n `169`; fx avg `-0.0103` n `6`; index avg `0.0432` n `27`; metal avg `0.0172` n `21`; unknown avg `165.1837` n `1212`
- 24h: commodity avg `0.1648` n `13`; crypto_alt avg `1.0492` n `240`; crypto_major avg `1.3968` n `8`; equity avg `0.5723` n `169`; fx avg `0.0066` n `6`; index avg `0.0454` n `27`; metal avg `0.0153` n `21`; unknown avg `112.3966` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1442`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
