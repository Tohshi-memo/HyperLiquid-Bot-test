# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T12:52:31.836116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `-0.0147` n `240`; crypto_major avg `0.0065` n `8`; equity avg `-0.0053` n `198`; fx avg `0.0` n `6`; index avg `-0.0031` n `27`; metal avg `0.0012` n `21`; unknown avg `-0.2217` n `1368`
- 1h: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.1887` n `240`; crypto_major avg `-0.124` n `8`; equity avg `-0.0226` n `198`; fx avg `0.001` n `6`; index avg `0.0016` n `27`; metal avg `0.0012` n `21`; unknown avg `3.7777` n `1344`
- 4h: commodity avg `0.0041` n `13`; crypto_alt avg `-0.3289` n `240`; crypto_major avg `0.0485` n `8`; equity avg `0.0169` n `198`; fx avg `-0.0076` n `6`; index avg `0.0013` n `27`; metal avg `0.0079` n `21`; unknown avg `14.1513` n `1336`
- 24h: commodity avg `-0.1075` n `13`; crypto_alt avg `-1.5989` n `240`; crypto_major avg `-2.1417` n `8`; equity avg `-0.2982` n `198`; fx avg `0.026` n `6`; index avg `-0.0335` n `27`; metal avg `-0.0061` n `21`; unknown avg `10.5487` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
