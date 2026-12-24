# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T11:52:44.182003+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.043` n `13`; crypto_alt avg `0.1156` n `240`; crypto_major avg `-0.1147` n `8`; equity avg `0.1176` n `198`; fx avg `0.0098` n `6`; index avg `0.0154` n `27`; metal avg `-0.0077` n `21`; unknown avg `1.1311` n `1368`
- 1h: commodity avg `0.041` n `13`; crypto_alt avg `0.1112` n `240`; crypto_major avg `-0.1204` n `8`; equity avg `0.262` n `198`; fx avg `0.0104` n `6`; index avg `0.0357` n `27`; metal avg `-0.0407` n `21`; unknown avg `1.4673` n `1350`
- 4h: commodity avg `0.0229` n `13`; crypto_alt avg `0.8472` n `240`; crypto_major avg `0.472` n `8`; equity avg `0.4222` n `198`; fx avg `-0.0118` n `6`; index avg `0.0207` n `27`; metal avg `-0.0855` n `21`; unknown avg `263.4282` n `1308`
- 24h: commodity avg `-0.2899` n `13`; crypto_alt avg `2.3981` n `240`; crypto_major avg `2.3802` n `8`; equity avg `2.2642` n `197`; fx avg `0.0058` n `6`; index avg `0.1422` n `27`; metal avg `0.6072` n `21`; unknown avg `24.8014` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
