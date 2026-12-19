# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T13:22:30.323883+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.0906` n `240`; crypto_major avg `-0.0618` n `8`; equity avg `0.0225` n `170`; fx avg `0.0009` n `6`; index avg `0.0056` n `27`; metal avg `-0.0257` n `21`; unknown avg `0.1751` n `1288`
- 1h: commodity avg `0.0392` n `13`; crypto_alt avg `0.0594` n `240`; crypto_major avg `0.0332` n `8`; equity avg `0.029` n `170`; fx avg `0.0` n `6`; index avg `0.0148` n `27`; metal avg `-0.0315` n `21`; unknown avg `0.2202` n `1272`
- 4h: commodity avg `0.022` n `13`; crypto_alt avg `-0.3914` n `240`; crypto_major avg `-0.0186` n `8`; equity avg `0.0014` n `170`; fx avg `-0.0034` n `6`; index avg `0.006` n `27`; metal avg `-0.0271` n `21`; unknown avg `0.3039` n `1228`
- 24h: commodity avg `0.0972` n `13`; crypto_alt avg `4.535` n `240`; crypto_major avg `6.2762` n `8`; equity avg `3.1758` n `170`; fx avg `-0.0596` n `6`; index avg `0.2315` n `27`; metal avg `0.1992` n `21`; unknown avg `4.5907` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
