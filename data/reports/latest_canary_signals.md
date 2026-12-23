# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T12:37:36.151358+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0641` n `13`; crypto_alt avg `0.3144` n `240`; crypto_major avg `0.0474` n `8`; equity avg `0.0003` n `188`; fx avg `-0.0048` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0461` n `21`; unknown avg `-0.0555` n `1374`
- 1h: commodity avg `0.1497` n `13`; crypto_alt avg `0.2503` n `240`; crypto_major avg `0.3475` n `8`; equity avg `-0.076` n `188`; fx avg `0.0029` n `6`; index avg `-0.017` n `27`; metal avg `-0.0552` n `21`; unknown avg `-0.2423` n `1344`
- 4h: commodity avg `-0.1822` n `13`; crypto_alt avg `0.181` n `240`; crypto_major avg `0.0221` n `8`; equity avg `0.1257` n `188`; fx avg `-0.026` n `6`; index avg `0.0117` n `27`; metal avg `0.073` n `21`; unknown avg `48.7611` n `1338`
- 24h: commodity avg `-0.3839` n `13`; crypto_alt avg `2.0765` n `240`; crypto_major avg `2.7299` n `8`; equity avg `-0.0399` n `188`; fx avg `-0.0694` n `6`; index avg `0.0888` n `27`; metal avg `0.2044` n `21`; unknown avg `2.9041` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1659`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0598`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
