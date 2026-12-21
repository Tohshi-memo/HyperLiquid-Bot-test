# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T17:37:31.466421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0612` n `13`; crypto_alt avg `-0.0941` n `240`; crypto_major avg `-0.0083` n `8`; equity avg `0.2387` n `188`; fx avg `0.0028` n `6`; index avg `0.0314` n `27`; metal avg `-0.0074` n `21`; unknown avg `3.9474` n `1292`
- 1h: commodity avg `0.0685` n `13`; crypto_alt avg `-0.0186` n `240`; crypto_major avg `-0.0825` n `8`; equity avg `0.4299` n `188`; fx avg `-0.0131` n `6`; index avg `0.0192` n `27`; metal avg `-0.022` n `21`; unknown avg `2.0035` n `1268`
- 4h: commodity avg `0.0712` n `13`; crypto_alt avg `-0.7656` n `240`; crypto_major avg `-0.0687` n `8`; equity avg `-0.4663` n `187`; fx avg `-0.0217` n `6`; index avg `-0.1044` n `27`; metal avg `-0.0749` n `21`; unknown avg `0.0337` n `1256`
- 24h: commodity avg `0.1218` n `13`; crypto_alt avg `-3.8099` n `240`; crypto_major avg `-3.0382` n `8`; equity avg `0.113` n `187`; fx avg `-0.1235` n `6`; index avg `-0.0237` n `27`; metal avg `-0.2202` n `21`; unknown avg `-0.5594` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1303`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
