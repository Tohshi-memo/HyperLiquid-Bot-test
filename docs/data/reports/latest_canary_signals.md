# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T09:37:44.011848+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `-0.1528` n `240`; crypto_major avg `-0.2249` n `8`; equity avg `0.0073` n `206`; fx avg `0.0013` n `6`; index avg `0.0001` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.4659` n `1373`
- 1h: commodity avg `-0.0171` n `13`; crypto_alt avg `-0.0402` n `240`; crypto_major avg `-0.2438` n `8`; equity avg `-0.0438` n `206`; fx avg `0.0102` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0035` n `21`; unknown avg `1.3919` n `1351`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `0.668` n `240`; crypto_major avg `0.4915` n `8`; equity avg `0.0875` n `206`; fx avg `0.0101` n `6`; index avg `0.0095` n `27`; metal avg `0.0117` n `21`; unknown avg `2.5729` n `1283`
- 24h: commodity avg `-0.054` n `13`; crypto_alt avg `0.1835` n `240`; crypto_major avg `0.4324` n `8`; equity avg `0.4543` n `203`; fx avg `-0.0106` n `6`; index avg `0.0021` n `27`; metal avg `0.0466` n `21`; unknown avg `155.0126` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
