# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T07:52:40.771631+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2969` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.9216` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.834` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.133` n `240`; crypto_major avg `0.0018` n `8`; equity avg `-0.0433` n `188`; fx avg `-0.0138` n `6`; index avg `0.0013` n `27`; metal avg `-0.0491` n `21`; unknown avg `1.4585` n `1294`
- 1h: commodity avg `0.0751` n `13`; crypto_alt avg `0.2123` n `240`; crypto_major avg `0.2369` n `8`; equity avg `-0.3969` n `188`; fx avg `-0.0149` n `6`; index avg `-0.0465` n `27`; metal avg `-0.0252` n `21`; unknown avg `0.8924` n `1274`
- 4h: commodity avg `0.2367` n `13`; crypto_alt avg `-1.6105` n `240`; crypto_major avg `-2.0602` n `8`; equity avg `-1.594` n `188`; fx avg `-0.0171` n `6`; index avg `-0.1386` n `27`; metal avg `-0.2262` n `21`; unknown avg `4.1209` n `1230`
- 24h: commodity avg `0.6865` n `13`; crypto_alt avg `-3.0663` n `240`; crypto_major avg `-2.9608` n `8`; equity avg `-3.0477` n `187`; fx avg `0.0465` n `6`; index avg `-0.2469` n `27`; metal avg `-0.5658` n `21`; unknown avg `0.5657` n `794`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
