# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T06:37:35.068125+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `0.1888` n `240`; crypto_major avg `0.2026` n `8`; equity avg `0.0644` n `206`; fx avg `0.0` n `6`; index avg `0.0015` n `27`; metal avg `0.0023` n `21`; unknown avg `0.4298` n `1367`
- 1h: commodity avg `0.0013` n `13`; crypto_alt avg `0.3557` n `240`; crypto_major avg `0.1215` n `8`; equity avg `0.0714` n `206`; fx avg `0.0059` n `6`; index avg `0.0056` n `27`; metal avg `0.0046` n `21`; unknown avg `220.9119` n `1333`
- 4h: commodity avg `-0.0169` n `13`; crypto_alt avg `0.6293` n `240`; crypto_major avg `0.455` n `8`; equity avg `0.1643` n `206`; fx avg `0.0126` n `6`; index avg `0.0046` n `27`; metal avg `0.0261` n `21`; unknown avg `137.0207` n `1195`
- 24h: commodity avg `-0.0794` n `13`; crypto_alt avg `-0.5426` n `240`; crypto_major avg `0.34` n `8`; equity avg `0.4585` n `203`; fx avg `-0.0173` n `6`; index avg `0.0062` n `27`; metal avg `0.0593` n `21`; unknown avg `160.2935` n `1019`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
