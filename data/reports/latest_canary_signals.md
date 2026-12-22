# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T19:07:31.357574+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `0.1207` n `240`; crypto_major avg `0.0217` n `8`; equity avg `0.1104` n `188`; fx avg `0.0017` n `6`; index avg `0.0039` n `27`; metal avg `0.0503` n `21`; unknown avg `1.195` n `1344`
- 1h: commodity avg `-0.0205` n `13`; crypto_alt avg `0.5733` n `240`; crypto_major avg `0.4792` n `8`; equity avg `0.7144` n `188`; fx avg `-0.0017` n `6`; index avg `0.0678` n `27`; metal avg `0.1111` n `21`; unknown avg `0.5961` n `1348`
- 4h: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.3122` n `240`; crypto_major avg `-0.2709` n `8`; equity avg `0.2114` n `188`; fx avg `-0.0221` n `6`; index avg `0.0656` n `27`; metal avg `-0.0948` n `21`; unknown avg `0.634` n `1334`
- 24h: commodity avg `0.7417` n `13`; crypto_alt avg `-1.0483` n `240`; crypto_major avg `-0.0034` n `8`; equity avg `-2.3432` n `188`; fx avg `0.0731` n `6`; index avg `-0.1777` n `27`; metal avg `-0.2604` n `21`; unknown avg `0.0058` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
