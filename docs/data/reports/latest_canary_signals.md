# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T11:07:42.140542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.54` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0432` n `13`; crypto_alt avg `-0.1445` n `240`; crypto_major avg `0.1172` n `8`; equity avg `0.1804` n `206`; fx avg `0.0036` n `6`; index avg `0.0219` n `27`; metal avg `0.0246` n `21`; unknown avg `0.9565` n `1350`
- 1h: commodity avg `-0.0698` n `13`; crypto_alt avg `-0.048` n `240`; crypto_major avg `-0.0607` n `8`; equity avg `0.2193` n `206`; fx avg `-0.0193` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0119` n `21`; unknown avg `2.4177` n `1354`
- 4h: commodity avg `-0.03` n `13`; crypto_alt avg `-0.6131` n `240`; crypto_major avg `-0.5501` n `8`; equity avg `-0.2212` n `206`; fx avg `0.0511` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0739` n `21`; unknown avg `5.2666` n `1214`
- 24h: commodity avg `-0.3722` n `13`; crypto_alt avg `-3.765` n `240`; crypto_major avg `-2.9181` n `8`; equity avg `-1.9441` n `206`; fx avg `0.1087` n `6`; index avg `-0.1452` n `27`; metal avg `-0.3698` n `21`; unknown avg `89.9778` n `1059`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
