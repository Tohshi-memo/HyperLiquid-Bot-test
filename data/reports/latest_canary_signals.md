# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T01:07:33.302819+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `-0.0797` n `240`; crypto_major avg `0.0062` n `8`; equity avg `-0.0003` n `170`; fx avg `0.001` n `6`; index avg `0.0026` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.1066` n `1272`
- 1h: commodity avg `0.0012` n `13`; crypto_alt avg `0.0148` n `240`; crypto_major avg `0.1078` n `8`; equity avg `-0.0187` n `170`; fx avg `-0.0003` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0022` n `21`; unknown avg `3.6245` n `1266`
- 4h: commodity avg `0.0249` n `13`; crypto_alt avg `0.4512` n `240`; crypto_major avg `0.208` n `8`; equity avg `-0.0445` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0052` n `27`; metal avg `-0.007` n `21`; unknown avg `-0.26` n `1230`
- 24h: commodity avg `-0.0486` n `13`; crypto_alt avg `1.3623` n `240`; crypto_major avg `1.5919` n `8`; equity avg `-0.0176` n `170`; fx avg `0.0049` n `6`; index avg `0.0057` n `27`; metal avg `0.0156` n `21`; unknown avg `5.1883` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0598`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
