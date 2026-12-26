# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T15:22:32.726404+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `0.0126` n `240`; crypto_major avg `0.1868` n `8`; equity avg `0.0043` n `198`; fx avg `0.0003` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0` n `21`; unknown avg `-0.1193` n `1376`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `0.1505` n `240`; crypto_major avg `0.1856` n `8`; equity avg `0.0154` n `198`; fx avg `0.0066` n `6`; index avg `0.0007` n `27`; metal avg `0.0062` n `21`; unknown avg `-0.3813` n `1358`
- 4h: commodity avg `-0.0089` n `13`; crypto_alt avg `0.207` n `240`; crypto_major avg `0.3286` n `8`; equity avg `0.0062` n `198`; fx avg `0.0159` n `6`; index avg `-0.0032` n `27`; metal avg `0.0123` n `21`; unknown avg `3.2851` n `1346`
- 24h: commodity avg `-0.1636` n `13`; crypto_alt avg `0.2109` n `240`; crypto_major avg `0.0752` n `8`; equity avg `0.1002` n `198`; fx avg `0.0549` n `6`; index avg `0.0096` n `27`; metal avg `0.0214` n `21`; unknown avg `275.7421` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
