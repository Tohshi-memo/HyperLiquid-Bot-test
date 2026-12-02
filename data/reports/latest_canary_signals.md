# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T20:22:38.023016+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.032` n `13`; crypto_alt avg `0.2443` n `240`; crypto_major avg `0.0968` n `8`; equity avg `-0.1087` n `168`; fx avg `0.0041` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0085` n `21`; unknown avg `0.05` n `1265`
- 1h: commodity avg `-0.1126` n `13`; crypto_alt avg `0.1068` n `240`; crypto_major avg `0.1874` n `8`; equity avg `0.2228` n `168`; fx avg `0.0103` n `6`; index avg `0.0207` n `27`; metal avg `0.0106` n `21`; unknown avg `193.131` n `1251`
- 4h: commodity avg `0.013` n `13`; crypto_alt avg `0.2402` n `240`; crypto_major avg `0.6111` n `8`; equity avg `1.265` n `168`; fx avg `-0.0101` n `6`; index avg `0.1041` n `27`; metal avg `0.1857` n `21`; unknown avg `43.0083` n `1225`
- 24h: commodity avg `0.1603` n `13`; crypto_alt avg `-0.7906` n `240`; crypto_major avg `-0.9161` n `8`; equity avg `0.1146` n `168`; fx avg `-0.0691` n `6`; index avg `0.0063` n `27`; metal avg `0.7679` n `21`; unknown avg `5.4422` n `1096`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
