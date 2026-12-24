# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T04:52:36.001057+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0193` n `13`; crypto_alt avg `0.0769` n `240`; crypto_major avg `0.0268` n `8`; equity avg `-0.0246` n `196`; fx avg `-0.0076` n `6`; index avg `-0.0027` n `27`; metal avg `0.0054` n `21`; unknown avg `-0.091` n `1366`
- 1h: commodity avg `-0.0405` n `13`; crypto_alt avg `-0.1635` n `240`; crypto_major avg `0.2311` n `8`; equity avg `0.049` n `196`; fx avg `-0.0098` n `6`; index avg `-0.006` n `27`; metal avg `0.0525` n `21`; unknown avg `-0.0972` n `1326`
- 4h: commodity avg `-0.1048` n `13`; crypto_alt avg `-0.0126` n `240`; crypto_major avg `0.473` n `8`; equity avg `0.0832` n `196`; fx avg `0.037` n `6`; index avg `0.0036` n `27`; metal avg `0.2885` n `21`; unknown avg `-0.3486` n `1326`
- 24h: commodity avg `-0.7922` n `13`; crypto_alt avg `0.7997` n `240`; crypto_major avg `0.9575` n `8`; equity avg `1.6896` n `196`; fx avg `-0.0047` n `6`; index avg `0.1352` n `27`; metal avg `0.7964` n `21`; unknown avg `3.6908` n `1090`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
