# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T18:22:32.719096+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0764` n `13`; crypto_alt avg `0.0605` n `240`; crypto_major avg `0.1423` n `8`; equity avg `0.0186` n `196`; fx avg `0.0038` n `6`; index avg `0.0086` n `27`; metal avg `0.0097` n `21`; unknown avg `0.1436` n `1366`
- 1h: commodity avg `-0.0643` n `13`; crypto_alt avg `0.4575` n `240`; crypto_major avg `0.5671` n `8`; equity avg `0.5129` n `196`; fx avg `0.0015` n `6`; index avg `0.0357` n `27`; metal avg `-0.0144` n `21`; unknown avg `2.0618` n `1344`
- 4h: commodity avg `0.0523` n `13`; crypto_alt avg `0.7187` n `240`; crypto_major avg `0.9669` n `8`; equity avg `1.2437` n `196`; fx avg `-0.0102` n `6`; index avg `0.1145` n `27`; metal avg `0.3089` n `21`; unknown avg `2.6495` n `1326`
- 24h: commodity avg `-0.8228` n `13`; crypto_alt avg `3.1772` n `240`; crypto_major avg `3.4347` n `8`; equity avg `1.6015` n `194`; fx avg `-0.0809` n `6`; index avg `0.1655` n `27`; metal avg `0.3419` n `21`; unknown avg `5.4255` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1537`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0663`, n `668`, weak_sample_signal
