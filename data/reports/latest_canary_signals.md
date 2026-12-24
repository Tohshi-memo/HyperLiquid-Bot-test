# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T12:22:35.049284+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0681` n `13`; crypto_alt avg `0.0248` n `240`; crypto_major avg `-0.0022` n `8`; equity avg `-0.0405` n `198`; fx avg `0.0037` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0177` n `21`; unknown avg `-0.0842` n `1370`
- 1h: commodity avg `-0.1271` n `13`; crypto_alt avg `0.18` n `240`; crypto_major avg `0.1712` n `8`; equity avg `-0.0286` n `198`; fx avg `0.0204` n `6`; index avg `0.0032` n `27`; metal avg `-0.0687` n `21`; unknown avg `1.1822` n `1340`
- 4h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.4206` n `240`; crypto_major avg `0.0114` n `8`; equity avg `0.1733` n `198`; fx avg `0.0061` n `6`; index avg `0.004` n `27`; metal avg `-0.1545` n `21`; unknown avg `257.5809` n `1334`
- 24h: commodity avg `-0.4178` n `13`; crypto_alt avg `2.3305` n `240`; crypto_major avg `2.1092` n `8`; equity avg `2.0845` n `197`; fx avg `0.0199` n `6`; index avg `0.1291` n `27`; metal avg `0.5321` n `21`; unknown avg `24.5335` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
