# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T10:22:37.358258+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0264` n `13`; crypto_alt avg `-0.0944` n `240`; crypto_major avg `-0.0499` n `8`; equity avg `-0.0799` n `206`; fx avg `0.0139` n `6`; index avg `-0.0071` n `27`; metal avg `-0.012` n `21`; unknown avg `0.7466` n `1508`
- 1h: commodity avg `-0.0928` n `13`; crypto_alt avg `-0.012` n `240`; crypto_major avg `0.025` n `8`; equity avg `-0.0936` n `206`; fx avg `0.0137` n `6`; index avg `-0.0062` n `27`; metal avg `-0.0376` n `21`; unknown avg `2.4076` n `1484`
- 4h: commodity avg `-0.1346` n `13`; crypto_alt avg `0.5313` n `240`; crypto_major avg `-0.3764` n `8`; equity avg `-0.2822` n `206`; fx avg `-0.0421` n `6`; index avg `-0.0566` n `27`; metal avg `-0.2723` n `21`; unknown avg `1.1525` n `1424`
- 24h: commodity avg `-1.0989` n `13`; crypto_alt avg `1.2975` n `240`; crypto_major avg `-0.5808` n `8`; equity avg `-0.984` n `206`; fx avg `-0.1947` n `6`; index avg `-0.0652` n `27`; metal avg `-0.8357` n `21`; unknown avg `1.2` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.159`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
