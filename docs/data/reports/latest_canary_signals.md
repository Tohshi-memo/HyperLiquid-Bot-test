# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T13:07:34.367085+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1306` n `13`; crypto_alt avg `-0.0092` n `240`; crypto_major avg `-0.022` n `8`; equity avg `0.0585` n `188`; fx avg `-0.0068` n `6`; index avg `0.0098` n `27`; metal avg `-0.0167` n `21`; unknown avg `0.0453` n `1356`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.4057` n `240`; crypto_major avg `0.1116` n `8`; equity avg `0.0629` n `188`; fx avg `-0.0095` n `6`; index avg `0.005` n `27`; metal avg `-0.0195` n `21`; unknown avg `-0.0812` n `1358`
- 4h: commodity avg `-0.0908` n `13`; crypto_alt avg `0.0956` n `240`; crypto_major avg `-0.1043` n `8`; equity avg `0.07` n `188`; fx avg `-0.0632` n `6`; index avg `-0.0026` n `27`; metal avg `0.0085` n `21`; unknown avg `202.0224` n `1344`
- 24h: commodity avg `-0.8871` n `13`; crypto_alt avg `2.3791` n `240`; crypto_major avg `3.0857` n `8`; equity avg `0.4443` n `188`; fx avg `-0.0473` n `6`; index avg `0.158` n `27`; metal avg `0.3339` n `21`; unknown avg `3.1846` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1569`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
