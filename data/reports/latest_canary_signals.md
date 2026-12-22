# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T20:22:31.961386+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0238` n `13`; crypto_alt avg `0.0632` n `240`; crypto_major avg `-0.0163` n `8`; equity avg `-0.1235` n `188`; fx avg `-0.0073` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0152` n `21`; unknown avg `0.5764` n `1368`
- 1h: commodity avg `0.0211` n `13`; crypto_alt avg `0.8399` n `240`; crypto_major avg `0.9287` n `8`; equity avg `-0.2874` n `188`; fx avg `-0.0053` n `6`; index avg `-0.0098` n `27`; metal avg `-0.0335` n `21`; unknown avg `1.2723` n `1334`
- 4h: commodity avg `-0.0445` n `13`; crypto_alt avg `0.9042` n `240`; crypto_major avg `1.1435` n `8`; equity avg `0.1191` n `188`; fx avg `0.0211` n `6`; index avg `0.0425` n `27`; metal avg `-0.0162` n `21`; unknown avg `1.8868` n `1334`
- 24h: commodity avg `0.776` n `13`; crypto_alt avg `-0.0993` n `240`; crypto_major avg `1.1622` n `8`; equity avg `-2.8235` n `188`; fx avg `0.0691` n `6`; index avg `-0.2212` n `27`; metal avg `-0.2559` n `21`; unknown avg `1.2454` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1293`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
