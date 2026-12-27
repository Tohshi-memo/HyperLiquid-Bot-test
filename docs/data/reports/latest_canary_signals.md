# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T11:52:46.637241+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0252` n `13`; crypto_alt avg `0.1939` n `240`; crypto_major avg `0.3277` n `8`; equity avg `0.0304` n `206`; fx avg `0.0005` n `6`; index avg `0.0001` n `27`; metal avg `0.0018` n `21`; unknown avg `0.8454` n `1373`
- 1h: commodity avg `0.0361` n `13`; crypto_alt avg `0.0048` n `240`; crypto_major avg `0.2465` n `8`; equity avg `0.0372` n `206`; fx avg `-0.0042` n `6`; index avg `-0.0015` n `27`; metal avg `0.002` n `21`; unknown avg `0.2715` n `1349`
- 4h: commodity avg `0.0337` n `13`; crypto_alt avg `0.2303` n `240`; crypto_major avg `0.2699` n `8`; equity avg `-0.0164` n `206`; fx avg `0.007` n `6`; index avg `0.0087` n `27`; metal avg `0.011` n `21`; unknown avg `155.1288` n `1305`
- 24h: commodity avg `-0.0272` n `13`; crypto_alt avg `0.2833` n `240`; crypto_major avg `0.5615` n `8`; equity avg `0.4923` n `203`; fx avg `-0.0112` n `6`; index avg `0.0175` n `27`; metal avg `0.0543` n `21`; unknown avg `32.1942` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
