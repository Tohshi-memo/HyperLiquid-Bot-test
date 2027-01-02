# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T09:37:29.320811+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.9` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.042` n `13`; crypto_alt avg `-0.0829` n `240`; crypto_major avg `-0.0173` n `8`; equity avg `0.0172` n `212`; fx avg `-0.0053` n `6`; index avg `0.0055` n `27`; metal avg `0.0095` n `21`; unknown avg `-0.0643` n `1545`
- 1h: commodity avg `0.1941` n `13`; crypto_alt avg `0.1862` n `240`; crypto_major avg `0.3149` n `8`; equity avg `0.0587` n `212`; fx avg `-0.0045` n `6`; index avg `0.0236` n `27`; metal avg `0.0318` n `21`; unknown avg `0.3556` n `1521`
- 4h: commodity avg `0.4347` n `13`; crypto_alt avg `0.0418` n `240`; crypto_major avg `0.1345` n `8`; equity avg `-0.5654` n `212`; fx avg `-0.0037` n `6`; index avg `-0.0984` n `27`; metal avg `0.0347` n `21`; unknown avg `3.4526` n `1335`
- 24h: commodity avg `2.0362` n `13`; crypto_alt avg `-4.2665` n `240`; crypto_major avg `-4.0287` n `8`; equity avg `-2.2014` n `212`; fx avg `-0.0298` n `6`; index avg `-0.309` n `27`; metal avg `-0.1929` n `21`; unknown avg `1.5388` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2666`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1524`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1485`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1399`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
