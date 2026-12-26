# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T17:37:29.337413+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.102` n `240`; crypto_major avg `-0.1305` n `8`; equity avg `-0.0265` n `206`; fx avg `0.0022` n `6`; index avg `0.0009` n `27`; metal avg `-0.0007` n `21`; unknown avg `-0.0167` n `1371`
- 1h: commodity avg `0.0043` n `13`; crypto_alt avg `-0.0017` n `240`; crypto_major avg `-0.0091` n `8`; equity avg `-0.0144` n `203`; fx avg `0.0035` n `6`; index avg `0.0012` n `27`; metal avg `0.0007` n `21`; unknown avg `-0.3507` n `1341`
- 4h: commodity avg `0.0162` n `13`; crypto_alt avg `-0.3738` n `240`; crypto_major avg `-0.1143` n `8`; equity avg `0.0838` n `203`; fx avg `0.0094` n `6`; index avg `-0.0084` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.0363` n `1321`
- 24h: commodity avg `-0.1477` n `13`; crypto_alt avg `-0.124` n `240`; crypto_major avg `-0.1429` n `8`; equity avg `-0.0964` n `203`; fx avg `0.0537` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0151` n `21`; unknown avg `108.6315` n `1031`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
