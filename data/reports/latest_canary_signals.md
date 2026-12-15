# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T13:37:30.033925+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.9066` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7839` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0603` n `13`; crypto_alt avg `0.0331` n `240`; crypto_major avg `-0.1793` n `8`; equity avg `-0.4326` n `169`; fx avg `0.0058` n `6`; index avg `-0.0559` n `27`; metal avg `-0.1083` n `21`; unknown avg `0.4053` n `1280`
- 1h: commodity avg `0.0908` n `13`; crypto_alt avg `-0.4789` n `240`; crypto_major avg `-0.0454` n `8`; equity avg `-0.3002` n `169`; fx avg `0.004` n `6`; index avg `-0.0416` n `27`; metal avg `-0.1185` n `21`; unknown avg `0.1347` n `1264`
- 4h: commodity avg `0.1477` n `13`; crypto_alt avg `0.7263` n `240`; crypto_major avg `1.8338` n `8`; equity avg `0.0499` n `169`; fx avg `0.0392` n `6`; index avg `-0.006` n `27`; metal avg `-0.0728` n `21`; unknown avg `0.744` n `1250`
- 24h: commodity avg `-0.1745` n `13`; crypto_alt avg `-2.9067` n `240`; crypto_major avg `-2.3912` n `8`; equity avg `-1.1033` n `169`; fx avg `0.1481` n `6`; index avg `-0.1813` n `27`; metal avg `-0.296` n `21`; unknown avg `0.0112` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
