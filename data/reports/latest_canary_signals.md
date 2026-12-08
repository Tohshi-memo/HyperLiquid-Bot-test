# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T02:52:31.474410+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.8259` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1883` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0163` n `13`; crypto_alt avg `-0.2737` n `240`; crypto_major avg `-0.6525` n `8`; equity avg `-0.2487` n `169`; fx avg `0.0022` n `6`; index avg `-0.0341` n `27`; metal avg `-0.1196` n `21`; unknown avg `5.6763` n `1272`
- 1h: commodity avg `-0.0329` n `13`; crypto_alt avg `0.3749` n `240`; crypto_major avg `0.1567` n `8`; equity avg `0.6815` n `169`; fx avg `0.0105` n `6`; index avg `0.0814` n `27`; metal avg `-0.0044` n `21`; unknown avg `0.3584` n `1254`
- 4h: commodity avg `-0.0678` n `13`; crypto_alt avg `0.0703` n `240`; crypto_major avg `-1.1029` n `8`; equity avg `0.723` n `169`; fx avg `0.0264` n `6`; index avg `0.0854` n `27`; metal avg `0.0594` n `21`; unknown avg `-0.0952` n `1238`
- 24h: commodity avg `-1.1583` n `13`; crypto_alt avg `0.3001` n `240`; crypto_major avg `-2.0997` n `8`; equity avg `1.8224` n `169`; fx avg `0.0165` n `6`; index avg `-0.0583` n `27`; metal avg `-0.1195` n `21`; unknown avg `180.78` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1522`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
