# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T00:52:31.506723+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0112` n `13`; crypto_alt avg `0.0833` n `240`; crypto_major avg `0.1215` n `8`; equity avg `0.0382` n `198`; fx avg `-0.013` n `6`; index avg `0.0061` n `27`; metal avg `0.0085` n `21`; unknown avg `0.6018` n `1368`
- 1h: commodity avg `-0.0132` n `13`; crypto_alt avg `-0.2129` n `240`; crypto_major avg `-0.0582` n `8`; equity avg `-0.0201` n `198`; fx avg `-0.0132` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0015` n `21`; unknown avg `2.9717` n `1334`
- 4h: commodity avg `-0.0115` n `13`; crypto_alt avg `0.9712` n `240`; crypto_major avg `1.4464` n `8`; equity avg `0.3266` n `198`; fx avg `-0.0073` n `6`; index avg `0.0181` n `27`; metal avg `0.0293` n `21`; unknown avg `0.6325` n `1184`
- 24h: commodity avg `-0.4826` n `13`; crypto_alt avg `2.3564` n `240`; crypto_major avg `2.8897` n `8`; equity avg `0.8858` n `197`; fx avg `0.0762` n `6`; index avg `0.0287` n `27`; metal avg `0.3639` n `21`; unknown avg `0.7517` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
