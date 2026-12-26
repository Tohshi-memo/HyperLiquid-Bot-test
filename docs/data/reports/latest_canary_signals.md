# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T00:07:29.024387+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.0113` n `240`; crypto_major avg `-0.1028` n `8`; equity avg `-0.0067` n `198`; fx avg `0.0082` n `6`; index avg `0.0001` n `27`; metal avg `-0.0464` n `21`; unknown avg `-0.0313` n `1336`
- 1h: commodity avg `-0.0082` n `13`; crypto_alt avg `0.2638` n `240`; crypto_major avg `-0.256` n `8`; equity avg `0.0088` n `198`; fx avg `0.0027` n `6`; index avg `0.0049` n `27`; metal avg `-0.0422` n `21`; unknown avg `0.3239` n `1304`
- 4h: commodity avg `-0.0435` n `13`; crypto_alt avg `0.6779` n `240`; crypto_major avg `0.5983` n `8`; equity avg `0.1216` n `198`; fx avg `0.0364` n `6`; index avg `0.0152` n `27`; metal avg `-0.0315` n `21`; unknown avg `21.2746` n `1154`
- 24h: commodity avg `0.052` n `13`; crypto_alt avg `0.2787` n `240`; crypto_major avg `0.6245` n `8`; equity avg `-0.3215` n `198`; fx avg `-0.0074` n `6`; index avg `-0.0471` n `27`; metal avg `0.0349` n `21`; unknown avg `23.4933` n `1086`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
