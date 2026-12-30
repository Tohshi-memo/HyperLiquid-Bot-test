# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T08:22:34.487584+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0831` n `13`; crypto_alt avg `0.1471` n `240`; crypto_major avg `0.1161` n `8`; equity avg `0.0117` n `206`; fx avg `-0.0412` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0817` n `21`; unknown avg `0.5379` n `1508`
- 1h: commodity avg `-0.0761` n `13`; crypto_alt avg `0.5919` n `240`; crypto_major avg `0.2425` n `8`; equity avg `-0.115` n `206`; fx avg `-0.022` n `6`; index avg `-0.0373` n `27`; metal avg `-0.0808` n `21`; unknown avg `1.9143` n `1436`
- 4h: commodity avg `-0.2215` n `13`; crypto_alt avg `1.8695` n `240`; crypto_major avg `1.0672` n `8`; equity avg `0.2086` n `206`; fx avg `-0.0845` n `6`; index avg `-0.0267` n `27`; metal avg `0.1445` n `21`; unknown avg `117.784` n `1398`
- 24h: commodity avg `-0.8804` n `13`; crypto_alt avg `1.5375` n `240`; crypto_major avg `-0.519` n `8`; equity avg `-1.4466` n `206`; fx avg `-0.1712` n `6`; index avg `-0.1228` n `27`; metal avg `-0.6423` n `21`; unknown avg `1.4308` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1669`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1557`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
