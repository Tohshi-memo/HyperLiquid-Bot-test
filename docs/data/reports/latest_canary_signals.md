# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T10:52:30.462448+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.3447` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.946` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0174` n `13`; crypto_alt avg `-0.1224` n `240`; crypto_major avg `-0.1174` n `8`; equity avg `-0.0919` n `188`; fx avg `0.0038` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0356` n `21`; unknown avg `-0.0366` n `1296`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.112` n `240`; crypto_major avg `0.4219` n `8`; equity avg `-0.0287` n `188`; fx avg `-0.0034` n `6`; index avg `-0.0184` n `27`; metal avg `-0.0511` n `21`; unknown avg `-0.2981` n `1276`
- 4h: commodity avg `0.2672` n `13`; crypto_alt avg `1.2852` n `240`; crypto_major avg `1.8555` n `8`; equity avg `-0.4892` n `188`; fx avg `0.0424` n `6`; index avg `-0.0907` n `27`; metal avg `-0.0905` n `21`; unknown avg `0.7623` n `1228`
- 24h: commodity avg `0.7096` n `13`; crypto_alt avg `-0.9944` n `240`; crypto_major avg `-0.0484` n `8`; equity avg `-3.0509` n `187`; fx avg `0.0606` n `6`; index avg `-0.3127` n `27`; metal avg `-0.5642` n `21`; unknown avg `0.0613` n `978`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
