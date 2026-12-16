# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T12:07:27.868474+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0409` n `13`; crypto_alt avg `-0.0715` n `240`; crypto_major avg `-0.105` n `8`; equity avg `-0.0045` n `169`; fx avg `-0.019` n `6`; index avg `0.002` n `27`; metal avg `0.0049` n `21`; unknown avg `0.0364` n `1254`
- 1h: commodity avg `0.0995` n `13`; crypto_alt avg `-0.388` n `240`; crypto_major avg `0.0889` n `8`; equity avg `0.2738` n `169`; fx avg `-0.0721` n `6`; index avg `0.0198` n `27`; metal avg `0.077` n `21`; unknown avg `4.0328` n `1254`
- 4h: commodity avg `0.124` n `13`; crypto_alt avg `-0.9019` n `240`; crypto_major avg `-0.9284` n `8`; equity avg `0.1114` n `169`; fx avg `-0.0664` n `6`; index avg `0.0154` n `27`; metal avg `-0.1606` n `21`; unknown avg `3.9125` n `1230`
- 24h: commodity avg `0.2359` n `13`; crypto_alt avg `-0.4274` n `240`; crypto_major avg `-0.9723` n `8`; equity avg `0.5819` n `169`; fx avg `0.0219` n `6`; index avg `-0.0581` n `27`; metal avg `-0.2806` n `21`; unknown avg `43.8809` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1571`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1473`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1315`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
