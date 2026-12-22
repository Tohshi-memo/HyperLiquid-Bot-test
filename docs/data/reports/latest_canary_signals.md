# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T11:22:34.340856+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.8817` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.7126` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0648` n `13`; crypto_alt avg `-0.1095` n `240`; crypto_major avg `-0.2067` n `8`; equity avg `-0.1359` n `188`; fx avg `0.0004` n `6`; index avg `-0.0106` n `27`; metal avg `0.005` n `21`; unknown avg `0.0781` n `1280`
- 1h: commodity avg `-0.0369` n `13`; crypto_alt avg `0.3087` n `240`; crypto_major avg `0.4523` n `8`; equity avg `0.0245` n `188`; fx avg `-0.0052` n `6`; index avg `-0.0026` n `27`; metal avg `0.0479` n `21`; unknown avg `-0.1203` n `1238`
- 4h: commodity avg `0.2379` n `13`; crypto_alt avg `1.0663` n `240`; crypto_major avg `1.6169` n `8`; equity avg `-0.2648` n `188`; fx avg `0.0258` n `6`; index avg `-0.0554` n `27`; metal avg `-0.0957` n `21`; unknown avg `0.0926` n `1188`
- 24h: commodity avg `0.6809` n `13`; crypto_alt avg `-1.0201` n `240`; crypto_major avg `-0.2228` n `8`; equity avg `-2.9262` n `187`; fx avg `0.0739` n `6`; index avg `-0.3076` n `27`; metal avg `-0.5338` n `21`; unknown avg `0.3358` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
