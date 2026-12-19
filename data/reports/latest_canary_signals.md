# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T12:22:34.461248+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.011` n `13`; crypto_alt avg `-0.0761` n `240`; crypto_major avg `-0.1595` n `8`; equity avg `0.0142` n `170`; fx avg `-0.0002` n `6`; index avg `0.0027` n `27`; metal avg `0.0018` n `21`; unknown avg `-0.0476` n `1290`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.2039` n `240`; crypto_major avg `-0.3049` n `8`; equity avg `-0.0549` n `170`; fx avg `0.0008` n `6`; index avg `-0.0067` n `27`; metal avg `0.0085` n `21`; unknown avg `0.311` n `1260`
- 4h: commodity avg `-0.0335` n `13`; crypto_alt avg `-0.3259` n `240`; crypto_major avg `-0.3677` n `8`; equity avg `-0.109` n `170`; fx avg `-0.0079` n `6`; index avg `-0.0155` n `27`; metal avg `0.0009` n `21`; unknown avg `0.3005` n `1184`
- 24h: commodity avg `0.0794` n `13`; crypto_alt avg `4.0849` n `240`; crypto_major avg `5.4724` n `8`; equity avg `2.5997` n `170`; fx avg `-0.0864` n `6`; index avg `0.1804` n `27`; metal avg `0.236` n `21`; unknown avg `3.4262` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
