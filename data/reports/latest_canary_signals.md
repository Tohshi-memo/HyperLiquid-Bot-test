# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T06:22:49.792924+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `0.0868` n `240`; crypto_major avg `0.0097` n `8`; equity avg `0.0001` n `206`; fx avg `0.019` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0301` n `21`; unknown avg `0.1269` n `1507`
- 1h: commodity avg `0.0075` n `13`; crypto_alt avg `0.0152` n `240`; crypto_major avg `0.1866` n `8`; equity avg `0.0806` n `206`; fx avg `-0.0108` n `6`; index avg `-0.0029` n `27`; metal avg `-0.074` n `21`; unknown avg `1.349` n `1465`
- 4h: commodity avg `0.137` n `13`; crypto_alt avg `0.4007` n `240`; crypto_major avg `0.7234` n `8`; equity avg `0.1047` n `206`; fx avg `-0.0235` n `6`; index avg `0.0035` n `27`; metal avg `1.0904` n `21`; unknown avg `1.3838` n `1443`
- 24h: commodity avg `0.3972` n `13`; crypto_alt avg `3.0302` n `240`; crypto_major avg `3.3279` n `8`; equity avg `-0.8869` n `206`; fx avg `-0.1577` n `6`; index avg `-0.1848` n `27`; metal avg `0.7827` n `21`; unknown avg `13.6352` n `1092`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1741`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.168`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
