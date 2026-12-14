# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T11:07:28.369559+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0211` n `13`; crypto_alt avg `0.264` n `240`; crypto_major avg `0.1239` n `8`; equity avg `0.4297` n `169`; fx avg `-0.0091` n `6`; index avg `0.0281` n `27`; metal avg `0.0123` n `21`; unknown avg `-0.0002` n `1263`
- 1h: commodity avg `0.0023` n `13`; crypto_alt avg `0.068` n `240`; crypto_major avg `0.0283` n `8`; equity avg `-0.0776` n `169`; fx avg `0.0067` n `6`; index avg `-0.0221` n `27`; metal avg `-0.0214` n `21`; unknown avg `-0.0195` n `1265`
- 4h: commodity avg `0.0367` n `13`; crypto_alt avg `-0.5635` n `240`; crypto_major avg `-0.8728` n `8`; equity avg `-0.2399` n `169`; fx avg `0.0436` n `6`; index avg `-0.0408` n `27`; metal avg `-0.344` n `21`; unknown avg `385.8642` n `1061`
- 24h: commodity avg `0.2466` n `13`; crypto_alt avg `-0.2183` n `240`; crypto_major avg `-0.5954` n `8`; equity avg `-0.6214` n `169`; fx avg `0.0259` n `6`; index avg `-0.0505` n `27`; metal avg `-0.6038` n `21`; unknown avg `0.1599` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1706`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
