# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T21:52:32.236010+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.6131` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0299` n `13`; crypto_alt avg `-0.0263` n `240`; crypto_major avg `-0.0031` n `8`; equity avg `0.085` n `169`; fx avg `-0.0085` n `6`; index avg `0.0139` n `27`; metal avg `0.0049` n `21`; unknown avg `-0.0402` n `1280`
- 1h: commodity avg `0.0884` n `13`; crypto_alt avg `-0.2959` n `240`; crypto_major avg `-0.3608` n `8`; equity avg `-0.2834` n `169`; fx avg `-0.0324` n `6`; index avg `-0.0321` n `27`; metal avg `-0.0153` n `21`; unknown avg `4.7487` n `1236`
- 4h: commodity avg `0.1317` n `13`; crypto_alt avg `0.8335` n `240`; crypto_major avg `0.9057` n `8`; equity avg `-0.7074` n `169`; fx avg `-0.0246` n `6`; index avg `-0.078` n `27`; metal avg `-0.0504` n `21`; unknown avg `1.163` n `1224`
- 24h: commodity avg `-0.2336` n `13`; crypto_alt avg `-1.0569` n `240`; crypto_major avg `-0.9139` n `8`; equity avg `-0.8657` n `169`; fx avg `0.2249` n `6`; index avg `-0.2419` n `27`; metal avg `0.4086` n `21`; unknown avg `32.4508` n `1131`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
