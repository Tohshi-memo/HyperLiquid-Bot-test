# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T10:37:38.236412+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0031` n `13`; crypto_alt avg `0.0128` n `240`; crypto_major avg `0.0505` n `8`; equity avg `0.0047` n `206`; fx avg `-0.0023` n `6`; index avg `0.0033` n `27`; metal avg `0.001` n `21`; unknown avg `-0.2513` n `1371`
- 1h: commodity avg `-0.0051` n `13`; crypto_alt avg `0.0215` n `240`; crypto_major avg `0.0474` n `8`; equity avg `0.076` n `206`; fx avg `-0.0007` n `6`; index avg `0.0113` n `27`; metal avg `0.0073` n `21`; unknown avg `1.8987` n `1351`
- 4h: commodity avg `-0.0125` n `13`; crypto_alt avg `0.3347` n `240`; crypto_major avg `0.4171` n `8`; equity avg `0.0986` n `206`; fx avg `0.0035` n `6`; index avg `0.0152` n `27`; metal avg `0.0144` n `21`; unknown avg `3.5714` n `1303`
- 24h: commodity avg `-0.0654` n `13`; crypto_alt avg `0.5717` n `240`; crypto_major avg `0.6943` n `8`; equity avg `0.5495` n `203`; fx avg `-0.0137` n `6`; index avg `0.0148` n `27`; metal avg `0.0569` n `21`; unknown avg `155.0499` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
