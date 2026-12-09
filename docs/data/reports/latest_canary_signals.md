# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T03:37:26.939478+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.92` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2442` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0057` n `13`; crypto_alt avg `-0.1875` n `240`; crypto_major avg `-0.1606` n `8`; equity avg `-0.1185` n `169`; fx avg `-0.0039` n `6`; index avg `-0.0135` n `27`; metal avg `0.0425` n `21`; unknown avg `-0.1708` n `1274`
- 1h: commodity avg `-0.0604` n `13`; crypto_alt avg `-0.1583` n `240`; crypto_major avg `-0.2358` n `8`; equity avg `-0.2382` n `169`; fx avg `-0.0216` n `6`; index avg `-0.0089` n `27`; metal avg `0.2462` n `21`; unknown avg `-0.1153` n `1260`
- 4h: commodity avg `-0.0636` n `13`; crypto_alt avg `-1.123` n `240`; crypto_major avg `-1.2734` n `8`; equity avg `-0.6285` n `169`; fx avg `0.0156` n `6`; index avg `-0.0292` n `27`; metal avg `0.1816` n `21`; unknown avg `8.241` n `1240`
- 24h: commodity avg `0.1819` n `13`; crypto_alt avg `-0.8202` n `240`; crypto_major avg `-0.5505` n `8`; equity avg `-1.7116` n `169`; fx avg `0.0768` n `6`; index avg `-0.0452` n `27`; metal avg `-0.2939` n `21`; unknown avg `83.0088` n `1082`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
