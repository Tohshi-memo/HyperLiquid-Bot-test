# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T20:52:30.590087+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.1053` n `240`; crypto_major avg `-0.0376` n `8`; equity avg `0.0123` n `206`; fx avg `0.0008` n `6`; index avg `0.0008` n `27`; metal avg `-0.001` n `21`; unknown avg `0.6648` n `1369`
- 1h: commodity avg `0.0204` n `13`; crypto_alt avg `-0.0789` n `240`; crypto_major avg `-0.1139` n `8`; equity avg `0.2007` n `206`; fx avg `-0.0086` n `6`; index avg `0.0023` n `27`; metal avg `0.0042` n `21`; unknown avg `0.9291` n `1335`
- 4h: commodity avg `0.0343` n `13`; crypto_alt avg `0.0291` n `240`; crypto_major avg `0.0987` n `8`; equity avg `0.244` n `206`; fx avg `-0.0096` n `6`; index avg `0.0052` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.4236` n `1283`
- 24h: commodity avg `-0.0849` n `13`; crypto_alt avg `-0.2082` n `240`; crypto_major avg `-0.2529` n `8`; equity avg `0.1481` n `203`; fx avg `0.0481` n `6`; index avg `-0.0065` n `27`; metal avg `-0.0178` n `21`; unknown avg `117.3685` n `987`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
