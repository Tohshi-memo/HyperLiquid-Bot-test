# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T00:37:34.251851+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0178` n `13`; crypto_alt avg `-0.0596` n `240`; crypto_major avg `0.0023` n `8`; equity avg `-0.0285` n `196`; fx avg `-0.0049` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0176` n `21`; unknown avg `0.2417` n `1362`
- 1h: commodity avg `-0.0327` n `13`; crypto_alt avg `-0.1029` n `240`; crypto_major avg `0.1366` n `8`; equity avg `-0.0781` n `196`; fx avg `-0.0353` n `6`; index avg `-0.0267` n `27`; metal avg `-0.0382` n `21`; unknown avg `0.0545` n `1334`
- 4h: commodity avg `-0.1401` n `13`; crypto_alt avg `0.0824` n `240`; crypto_major avg `0.064` n `8`; equity avg `0.2829` n `196`; fx avg `-0.062` n `6`; index avg `0.0273` n `27`; metal avg `-0.0026` n `21`; unknown avg `-0.0443` n `1160`
- 24h: commodity avg `-0.761` n `13`; crypto_alt avg `0.3089` n `240`; crypto_major avg `-0.0364` n `8`; equity avg `1.119` n `196`; fx avg `-0.1272` n `6`; index avg `0.0476` n `27`; metal avg `0.2609` n `21`; unknown avg `1.5024` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
