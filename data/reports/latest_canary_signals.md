# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T11:07:32.776878+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0077` n `13`; crypto_alt avg `0.0348` n `240`; crypto_major avg `0.1929` n `8`; equity avg `0.019` n `170`; fx avg `-0.0153` n `6`; index avg `-0.0112` n `27`; metal avg `0.0213` n `21`; unknown avg `0.262` n `1263`
- 1h: commodity avg `-0.0142` n `13`; crypto_alt avg `0.4119` n `240`; crypto_major avg `0.7694` n `8`; equity avg `-0.0074` n `170`; fx avg `0.0108` n `6`; index avg `-0.0204` n `27`; metal avg `0.0493` n `21`; unknown avg `0.8727` n `1263`
- 4h: commodity avg `-0.1571` n `13`; crypto_alt avg `-0.2552` n `240`; crypto_major avg `0.0476` n `8`; equity avg `0.7364` n `170`; fx avg `0.0541` n `6`; index avg `0.0789` n `27`; metal avg `-0.1472` n `21`; unknown avg `-0.192` n `1167`
- 24h: commodity avg `-0.3366` n `13`; crypto_alt avg `0.5724` n `240`; crypto_major avg `-1.1019` n `8`; equity avg `0.9269` n `170`; fx avg `0.0181` n `6`; index avg `0.147` n `27`; metal avg `-0.1889` n `21`; unknown avg `279.9924` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
