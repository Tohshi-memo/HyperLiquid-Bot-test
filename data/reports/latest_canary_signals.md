# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T05:22:29.193407+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.771` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.7595` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0164` n `13`; crypto_alt avg `0.2397` n `240`; crypto_major avg `0.2863` n `8`; equity avg `-0.4181` n `169`; fx avg `-0.0105` n `6`; index avg `-0.032` n `27`; metal avg `-0.0742` n `21`; unknown avg `3.7951` n `1265`
- 1h: commodity avg `-0.1` n `13`; crypto_alt avg `0.0903` n `240`; crypto_major avg `-0.2508` n `8`; equity avg `-0.7627` n `169`; fx avg `-0.0041` n `6`; index avg `-0.0545` n `27`; metal avg `-0.1745` n `21`; unknown avg `160.2449` n `1249`
- 4h: commodity avg `-0.3215` n `13`; crypto_alt avg `-1.0357` n `240`; crypto_major avg `-2.2267` n `8`; equity avg `-3.9977` n `169`; fx avg `0.0137` n `6`; index avg `-0.4672` n `27`; metal avg `-0.7572` n `21`; unknown avg `176.5826` n `1225`
- 24h: commodity avg `-0.5191` n `13`; crypto_alt avg `-2.6367` n `240`; crypto_major avg `-4.2846` n `8`; equity avg `-2.1681` n `169`; fx avg `-0.063` n `6`; index avg `-0.3373` n `27`; metal avg `-0.4536` n `21`; unknown avg `417.7081` n `1010`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
