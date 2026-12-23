# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T16:07:34.735916+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1046` n `13`; crypto_alt avg `0.0528` n `240`; crypto_major avg `0.0197` n `8`; equity avg `0.0423` n `196`; fx avg `0.0036` n `6`; index avg `-0.0018` n `27`; metal avg `0.0108` n `21`; unknown avg `0.1189` n `1330`
- 1h: commodity avg `0.1651` n `13`; crypto_alt avg `0.3346` n `240`; crypto_major avg `0.346` n `8`; equity avg `-0.0903` n `196`; fx avg `0.0021` n `6`; index avg `-0.0241` n `27`; metal avg `-0.0036` n `21`; unknown avg `-0.1194` n `1330`
- 4h: commodity avg `-0.0388` n `13`; crypto_alt avg `-0.0951` n `240`; crypto_major avg `-0.7456` n `8`; equity avg `0.1371` n `196`; fx avg `-0.0248` n `6`; index avg `-0.007` n `27`; metal avg `-0.1487` n `21`; unknown avg `94.7988` n `1330`
- 24h: commodity avg `-0.8681` n `13`; crypto_alt avg `1.7296` n `240`; crypto_major avg `1.972` n `8`; equity avg `0.5809` n `194`; fx avg `-0.0652` n `6`; index avg `0.0841` n `27`; metal avg `-0.0827` n `21`; unknown avg `2.3661` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1763`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
