# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T10:52:34.416547+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.2193` n `240`; crypto_major avg `-0.0803` n `8`; equity avg `0.067` n `188`; fx avg `-0.0164` n `6`; index avg `0.0133` n `27`; metal avg `0.0049` n `21`; unknown avg `-0.0653` n `1376`
- 1h: commodity avg `0.0596` n `13`; crypto_alt avg `-0.207` n `240`; crypto_major avg `-0.105` n `8`; equity avg `0.2117` n `188`; fx avg `-0.0327` n `6`; index avg `0.0233` n `27`; metal avg `0.0158` n `21`; unknown avg `52.3805` n `1354`
- 4h: commodity avg `-0.3765` n `13`; crypto_alt avg `0.3883` n `240`; crypto_major avg `0.1312` n `8`; equity avg `0.837` n `188`; fx avg `0.0111` n `6`; index avg `0.0948` n `27`; metal avg `0.2524` n `21`; unknown avg `151.5584` n `1296`
- 24h: commodity avg `-0.395` n `13`; crypto_alt avg `1.2931` n `240`; crypto_major avg `1.9903` n `8`; equity avg `0.0376` n `188`; fx avg `-0.0419` n `6`; index avg `0.0989` n `27`; metal avg `0.2629` n `21`; unknown avg `3.8386` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1768`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
