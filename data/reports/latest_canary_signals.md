# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T09:07:27.871175+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0613` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.038` n `13`; crypto_alt avg `0.4503` n `240`; crypto_major avg `0.5268` n `8`; equity avg `0.2815` n `169`; fx avg `-0.0275` n `6`; index avg `0.0296` n `27`; metal avg `0.0624` n `21`; unknown avg `0.3468` n `1245`
- 1h: commodity avg `-0.1255` n `13`; crypto_alt avg `-0.1419` n `240`; crypto_major avg `-0.4924` n `8`; equity avg `0.3697` n `169`; fx avg `-0.0432` n `6`; index avg `0.035` n `27`; metal avg `0.1466` n `21`; unknown avg `0.0503` n `1173`
- 4h: commodity avg `-0.1872` n `13`; crypto_alt avg `-0.9279` n `240`; crypto_major avg `-1.1267` n `8`; equity avg `-0.4964` n `169`; fx avg `0.029` n `6`; index avg `-0.0654` n `27`; metal avg `-0.1862` n `21`; unknown avg `-0.4992` n `1145`
- 24h: commodity avg `-0.6054` n `13`; crypto_alt avg `-1.9298` n `240`; crypto_major avg `-3.1085` n `8`; equity avg `-1.7259` n `169`; fx avg `-0.0241` n `6`; index avg `-0.261` n `27`; metal avg `-0.5418` n `21`; unknown avg `436.4699` n `970`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
