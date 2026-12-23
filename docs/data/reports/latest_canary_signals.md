# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T12:07:34.955673+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0201` n `13`; crypto_alt avg `-0.0653` n `240`; crypto_major avg `0.1214` n `8`; equity avg `-0.0557` n `188`; fx avg `0.0079` n `6`; index avg `-0.001` n `27`; metal avg `0.0251` n `21`; unknown avg `-0.3382` n `1344`
- 1h: commodity avg `0.0202` n `13`; crypto_alt avg `0.0098` n `240`; crypto_major avg `0.0545` n `8`; equity avg `-0.2186` n `188`; fx avg `-0.0015` n `6`; index avg `-0.0191` n `27`; metal avg `-0.04` n `21`; unknown avg `-0.3088` n `1346`
- 4h: commodity avg `-0.1487` n `13`; crypto_alt avg `-0.1064` n `240`; crypto_major avg `-0.2832` n `8`; equity avg `-0.1337` n `188`; fx avg `-0.0077` n `6`; index avg `-0.0016` n `27`; metal avg `0.1138` n `21`; unknown avg `0.4398` n `1332`
- 24h: commodity avg `-0.4896` n `13`; crypto_alt avg `1.6142` n `240`; crypto_major avg `2.5773` n `8`; equity avg `-0.1648` n `188`; fx avg `-0.0601` n `6`; index avg `0.0858` n `27`; metal avg `0.2118` n `21`; unknown avg `3.0039` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1761`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0597`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0548`, n `668`, weak_sample_signal
