# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T01:07:32.641151+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.0534` n `240`; crypto_major avg `-0.0189` n `8`; equity avg `0.0309` n `198`; fx avg `-0.0009` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0041` n `21`; unknown avg `-0.1599` n `1348`
- 1h: commodity avg `-0.025` n `13`; crypto_alt avg `-0.0637` n `240`; crypto_major avg `0.1137` n `8`; equity avg `0.0347` n `198`; fx avg `-0.0149` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0132` n `21`; unknown avg `-0.5553` n `1346`
- 4h: commodity avg `-0.002` n `13`; crypto_alt avg `0.8481` n `240`; crypto_major avg `1.3575` n `8`; equity avg `0.3475` n `198`; fx avg `-0.0083` n `6`; index avg `0.0103` n `27`; metal avg `0.0198` n `21`; unknown avg `315.6879` n `1326`
- 24h: commodity avg `-0.5059` n `13`; crypto_alt avg `2.2231` n `240`; crypto_major avg `2.6891` n `8`; equity avg `1.0496` n `197`; fx avg `0.0534` n `6`; index avg `0.0423` n `27`; metal avg `0.3756` n `21`; unknown avg `0.5608` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
