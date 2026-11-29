# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T15:22:25.537452+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6859` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.5036` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0027` n `13`; crypto_alt avg `0.1935` n `239`; crypto_major avg `0.1779` n `8`; equity avg `-0.0577` n `168`; fx avg `-0.0008` n `6`; index avg `-0.0297` n `27`; metal avg `0.0042` n `20`; unknown avg `1.0913` n `1265`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `0.428` n `239`; crypto_major avg `0.6479` n `8`; equity avg `0.1926` n `168`; fx avg `0.0046` n `6`; index avg `-0.0149` n `27`; metal avg `0.0268` n `20`; unknown avg `18.8721` n `1247`
- 4h: commodity avg `-0.0651` n `13`; crypto_alt avg `2.4539` n `239`; crypto_major avg `2.6208` n `8`; equity avg `1.2899` n `168`; fx avg `0.0163` n `6`; index avg `0.1194` n `27`; metal avg `0.1172` n `20`; unknown avg `203.1576` n `1240`
- 24h: commodity avg `0.0358` n `13`; crypto_alt avg `-0.1081` n `239`; crypto_major avg `1.2526` n `8`; equity avg `1.5318` n `168`; fx avg `0.0169` n `6`; index avg `0.1633` n `27`; metal avg `0.0662` n `20`; unknown avg `47.9436` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1573`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
