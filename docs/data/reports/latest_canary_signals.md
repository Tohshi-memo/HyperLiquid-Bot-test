# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T18:52:32.977423+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.009` n `13`; crypto_alt avg `0.0391` n `240`; crypto_major avg `-0.037` n `8`; equity avg `0.0289` n `206`; fx avg `-0.0016` n `6`; index avg `0.0025` n `27`; metal avg `-0.0044` n `21`; unknown avg `0.658` n `1373`
- 1h: commodity avg `0.0269` n `13`; crypto_alt avg `0.1682` n `240`; crypto_major avg `0.3366` n `8`; equity avg `0.0236` n `206`; fx avg `-0.0008` n `6`; index avg `0.0032` n `27`; metal avg `0.0021` n `21`; unknown avg `3.4631` n `1311`
- 4h: commodity avg `0.0375` n `13`; crypto_alt avg `-0.0323` n `240`; crypto_major avg `0.2435` n `8`; equity avg `0.0676` n `203`; fx avg `0.0078` n `6`; index avg `-0.0043` n `27`; metal avg `-0.005` n `21`; unknown avg `1.1973` n `1283`
- 24h: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.0844` n `240`; crypto_major avg `-0.1227` n `8`; equity avg `-0.0771` n `203`; fx avg `0.0525` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0185` n `21`; unknown avg `117.441` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
