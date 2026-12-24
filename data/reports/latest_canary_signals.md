# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T08:22:29.760919+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `0.0669` n `240`; crypto_major avg `0.1294` n `8`; equity avg `0.0807` n `196`; fx avg `-0.0075` n `6`; index avg `0.0071` n `27`; metal avg `0.0151` n `21`; unknown avg `0.6387` n `1370`
- 1h: commodity avg `-0.0756` n `13`; crypto_alt avg `0.5538` n `240`; crypto_major avg `0.531` n `8`; equity avg `0.1337` n `196`; fx avg `0.0051` n `6`; index avg `0.0046` n `27`; metal avg `0.0201` n `21`; unknown avg `6.2762` n `1312`
- 4h: commodity avg `-0.1584` n `13`; crypto_alt avg `1.2837` n `240`; crypto_major avg `1.3799` n `8`; equity avg `0.2947` n `196`; fx avg `0.0041` n `6`; index avg `0.0096` n `27`; metal avg `0.1941` n `21`; unknown avg `8.766` n `1262`
- 24h: commodity avg `-0.6136` n `13`; crypto_alt avg `1.896` n `240`; crypto_major avg `2.1819` n `8`; equity avg `1.8561` n `196`; fx avg `0.0116` n `6`; index avg `0.1299` n `27`; metal avg `0.8227` n `21`; unknown avg `27.2573` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
