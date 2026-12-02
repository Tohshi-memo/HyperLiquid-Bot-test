# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T03:07:35.405893+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0238` n `13`; crypto_alt avg `0.0054` n `240`; crypto_major avg `0.0452` n `8`; equity avg `-0.0541` n `168`; fx avg `0.0107` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0496` n `21`; unknown avg `-0.0928` n `1252`
- 1h: commodity avg `0.0114` n `13`; crypto_alt avg `0.1358` n `240`; crypto_major avg `0.2679` n `8`; equity avg `-0.8414` n `168`; fx avg `0.0048` n `6`; index avg `-0.0863` n `27`; metal avg `-0.0082` n `21`; unknown avg `0.5987` n `1260`
- 4h: commodity avg `0.1383` n `13`; crypto_alt avg `-0.3443` n `240`; crypto_major avg `-0.1191` n `8`; equity avg `-0.7082` n `168`; fx avg `-0.0375` n `6`; index avg `-0.0131` n `27`; metal avg `-0.2681` n `21`; unknown avg `441.4963` n `1250`
- 24h: commodity avg `1.2254` n `13`; crypto_alt avg `-1.7506` n `240`; crypto_major avg `-1.5977` n `8`; equity avg `-0.5819` n `168`; fx avg `0.0479` n `6`; index avg `-0.0175` n `27`; metal avg `-0.2643` n `21`; unknown avg `1.9579` n `1100`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0458`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0449`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0437`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0433`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0429`, n `668`, weak_sample_signal
