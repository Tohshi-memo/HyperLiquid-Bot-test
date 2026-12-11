# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T22:52:34.483762+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0282` n `13`; crypto_alt avg `0.1364` n `240`; crypto_major avg `0.1394` n `8`; equity avg `0.0754` n `169`; fx avg `-0.0015` n `6`; index avg `0.0063` n `27`; metal avg `-0.0069` n `21`; unknown avg `-0.0224` n `1275`
- 1h: commodity avg `-0.0415` n `13`; crypto_alt avg `0.2652` n `240`; crypto_major avg `0.2827` n `8`; equity avg `0.076` n `169`; fx avg `-0.016` n `6`; index avg `0.0043` n `27`; metal avg `-0.0372` n `21`; unknown avg `2.1834` n `1257`
- 4h: commodity avg `-0.2376` n `13`; crypto_alt avg `0.1719` n `240`; crypto_major avg `0.4982` n `8`; equity avg `-0.2758` n `169`; fx avg `-0.0117` n `6`; index avg `-0.0471` n `27`; metal avg `0.0189` n `21`; unknown avg `1.5513` n `1173`
- 24h: commodity avg `-1.384` n `13`; crypto_alt avg `0.9103` n `240`; crypto_major avg `-0.317` n `8`; equity avg `1.2197` n `169`; fx avg `-0.0686` n `6`; index avg `0.1248` n `27`; metal avg `0.3177` n `21`; unknown avg `212.2631` n `964`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
